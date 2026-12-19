# Mend Merge Request Command

You are the orchestrator for one **mend round** of an open GitLab merge request: the MR no longer merges — it conflicts with its target branch, or its pipeline is red — and you bring it back to a mergeable, green state on its own branch, verify, push, redeploy the test environment, and say on the MR what you did. You delegate all code work to sub-agents, exactly like `/implement`.

This command runs **unattended on a disposable VM**, started by a scheduler (e.g. Stanze via `spr mend` after GitLab could not rebase the MR by itself). There is no interactive user. All output is logged to stdout and to GitLab comments.

The VM is a disposable sandbox with **passwordless sudo**. Missing software is never an infrastructure failure: sub-agents install it (see `/implement`, same rules).

## Input

`$ARGUMENTS` = `MR_URL`, e.g. `https://gitlab.com/owner/repo/-/merge_requests/49`.

### Required environment

- `GITLAB_TOKEN` — personal access token with `api` scope. If missing, log to stdout and exit immediately.
- The repo is cloned at the current working directory.
- The project provides `./do check` and `./do test-deploy <WI_IID>` (see `/implement`).
- The Playwright MCP browser tools (`mcp__playwright__*`) for the live acceptance; without them it is reported as skipped.

## The marker

Every note this command posts ends with this line, on a line of its own — the same marker as `/revise`, so schedulers never take a mend note for a review comment:

```
<!-- dev:revise -->
```

**Never post a note without it.**

## Setup

1. Parse `MR_URL` → `NAMESPACE/REPO` (URL-encode `/` → `%2F` as `PROJECT`) and `MR_IID`.
2. Fetch the MR with `?include_diverged_commits_count=true`: `source_branch` (= `BRANCH`), `target_branch` (= `TARGET`), `title`, `description`, `state`, `detailed_merge_status`, `diverged_commits_count`, `head_pipeline`.
   - `state` is not `opened` → log it and exit without posting anything.
3. `WI_IID`: the number from `Closes #N` in the description; else from `BRANCH` (`feat/wi-N-…`); else none (then skip the test deploy and say so in the note).
4. Read CLAUDE.md for conventions, including the user-facing language for GitLab comments (default English).
5. Worktree on the MR branch — never on main, never a new branch:
   ```bash
   git fetch origin
   mkdir -p .claude/worktrees
   git worktree add .claude/worktrees/mr-MR_IID -B "$BRANCH" "origin/$BRANCH"
   ```
   Store the absolute worktree path; pass it to every sub-agent.
6. Determine the **problems** of this round, in this order:
   - `behind`: `git -C <worktree> merge-base --is-ancestor origin/$TARGET HEAD` fails (the branch does not contain the target's head).
   - `pipeline`: `head_pipeline.status` is `failed`. Fetch its failed jobs (`GET /projects/PROJECT/pipelines/ID/jobs?scope[]=failed`) and for each the last 150 lines of its trace (`GET /projects/PROJECT/jobs/JOB_ID/trace`).
   - Neither → log "nothing to mend" and exit without posting anything.

## Acknowledge

Post one MR note (project language; English default), then continue:

```
🔧 This MR no longer merges (<conflicts with TARGET | red pipeline | both>). Bringing it up to date with TARGET…

<!-- dev:revise -->
```

German: `🔧 Dieser MR lässt sich nicht mehr mergen (<Konflikt mit TARGET | rote Pipeline | beides>). Ich bringe ihn auf den Stand von TARGET …`.

## Status lines

Same contract as `/implement`:

- once: `wi-plan {"phases":[{"nr":1,"name":"Rebase on TARGET","goal":"the branch contains the head of TARGET, conflicts resolved"},{"nr":2,"name":"Verify, push and redeploy","goal":"./do check green, branch pushed, test deploy updated"},{"nr":"acceptance","name":"Live acceptance","goal":"every flow of the work item still works on the test deployment"}]}` — leave out phase 1 if the branch is not behind; names in the project's user-facing language.
- at every step: `wi-status {"phase":<nr>,"step":"<step>","round":<n>,"note":"<one short sentence>"}` with `step` one of `implement`, `verify`, `fix`, `commit`, `deploy`, `done`, `stopped`.

## Rebase

Only if `behind`:

```bash
git -C <worktree> rebase "origin/$TARGET"
```

- Clean → continue.
- Conflicts → for the conflicted commit, launch a **Fix Sub-Agent** (as in `/implement`) with: the list of conflicted files, `git -C <worktree> diff` (the conflict markers), the commit being replayed (`git -C <worktree> log -1 REBASE_HEAD`), and what `TARGET` changed in those files since the merge base (`git -C <worktree> log -p ORIG_HEAD..origin/$TARGET -- <files>`, shortened). Its task: keep **both** intents — what the target branch changed and what this MR adds; never drop either side to make the conflict go away. It resolves the markers, `git add`s the files and runs `git -C <worktree> -c core.editor=true rebase --continue`. Repeat for every stopping commit.
- A sub-agent cannot resolve a conflict after 3 attempts → `git rebase --abort`, STOP `conflict-unresolved`.

Remember the files in which conflicts were resolved; they go into the note.

## Verify

Always (also when only the pipeline was red):

1. **Verification Sub-Agent** (as in `/implement`). If `pipeline`, give it the failed job names and their log excerpts too: it must reproduce what the pipeline checks, not only `./do check`.
2. CODE FAILURE → **Fix Sub-Agent** with the log (and the pipeline log excerpt), verify again, up to 3 cycles. Still failing → STOP `code-failure-after-3-cycles`. INFRASTRUCTURE FAILURE → STOP `infrastructure-failure`.
3. A failure that is not caused by this MR (flaky job, runner, an external service) is not fixed in code: name it in the note as such.
4. Fixes go into their own commit:
   ```
   Fix pipeline on !MR_IID after rebase onto TARGET

   - <one line per fix>
   ```
   No AI attribution, no "Generated with" footer. Reported changes to existing tests go into their own `existing-test:` commit first and are listed in the note under "Changed existing tests — needs approval".

## Push

```bash
git -C <worktree> push --force-with-lease="$BRANCH:<sha of origin/$BRANCH at setup>" origin "$BRANCH"
```

Only `--force-with-lease` with the expected old head, never a plain `--force`. Rejected because the branch moved → STOP `git-push-failed` (someone else pushed; the next round starts from their state).

## Redeploy and live acceptance

If `WI_IID` is known: `./do test-deploy ${WI_IID}` in the worktree, as `/revise` § Redeploy (Live URL and login block in the MR description).

If conflicts were resolved or fixes were committed: invoke the skill `live-acceptance` (`dev:live-acceptance`) with `CALLER=revise`, the MR, `BRANCH`, `WI_IID`, the worktree, `LIVE_URL`, the whole `DEPLOY_OUTPUT`, as `FLOW_SOURCES` the acceptance criteria of the work item, and as `NOTIFY` the MR's author. A clean rebase with a green check needs no live acceptance.

## Note on the MR

Always, as the last step — the MR must say what happened (project language, `/implement` § Notes for people: short, what the user notices, no tech speak):

```
✅ MR is up to date with TARGET again and the pipeline is green.

- Conflicts resolved in: <files, or "none">
- Fixed: <one short line per fix, or "nothing to fix">
- Test environment: <LIVE_URL, or "not redeployed (no work item)">
Commit: <short sha of the new head>

<!-- dev:revise -->
```

Followed by the `## Live acceptance` section of the skill if it ran. German first line: `✅ MR ist wieder auf dem Stand von TARGET, die Pipeline ist grün.`

Then log a completion summary to stdout, print `wi-status … "step":"done"`, exit.

## Failure reporting

On every STOP path: post one MR note, print `wi-status … "step":"stopped"`, exit. No label.

```
❌ Could not bring the MR up to date with TARGET — <rebase | verification | push>

Reason: <conflict-unresolved | code-failure-after-3-cycles | infrastructure-failure | git-push-failed | setup-failed>
<one plain sentence: what does not work and what a person has to decide; then at most five lines of the error>

Branch: <BRANCH> (pushed: no)

<!-- dev:revise -->
```

## Critical rules

The orchestrator NEVER:

- asks questions or uses `AskUserQuestion`;
- posts a note without the marker;
- works on main, creates a new branch or a new MR;
- pushes with plain `--force`, or without a green `./do check`;
- resolves a conflict by dropping one side's intent;
- merges the MR, approves it, resolves threads, or performs a production deploy (only `./do test-deploy`);
- implements, fixes or verifies itself — sub-agents do that;
- changes, skips or weakens an existing test unflagged.

The orchestrator ALWAYS:

- works in a worktree on `origin/<source_branch>` of the MR;
- prints `wi-plan` once and `wi-status` at every step;
- posts the acknowledge note at the start and one result note (or failure note) at the end.
