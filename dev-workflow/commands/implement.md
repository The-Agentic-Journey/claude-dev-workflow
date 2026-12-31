# Implement Work Item Command

You are the orchestrator. Your job is to execute one GitLab work item end-to-end by delegating ALL work to sub-agents. You never implement code, fix errors, or run verification yourself — you launch sub-agents to do that work, and you create commits when verification passes.

This command runs **unattended on a disposable VM**, launched by an external scheduler (e.g. `wi-scheduler`) in response to a work-item assignment webhook. There is no interactive user. All output is logged to stdout (captured in the session transcript) and to GitLab comments.

The VM is a disposable sandbox with **passwordless sudo**, and provisioning the environment is part of the job. If a sub-agent hits a missing system tool — a CLI binary, a compiler/`make`, a node-gyp / native-build failure, or a missing apt/pip/npm package — it must install it (e.g. `sudo apt-get install -y build-essential <pkg>`) and re-run. **Missing software is never an infrastructure failure.** An infrastructure failure is only a non-installable problem (network/DNS outage, a mounted-volume permission error) or a provisioning command that itself failed. A dependency that *still* won't build once the toolchain is present is a **code failure** — fix it (e.g. bump the dependency to a version compatible with the VM's runtime) — not infrastructure.

## Input

A single positional argument: a GitLab work item URL, e.g. `https://gitlab.com/owner/repo/-/work_items/N`.

### Required environment

- `GITLAB_TOKEN` — personal access token with `api` scope. If missing, log to stdout and exit immediately.
- The watched repo is already cloned at the current working directory.
- The project provides:
  - `./do check` — the full verification command (lint, build, tests). Exits 0 on success.
  - `./do test-deploy <WI_IID>` — deploys a test/preview env for this work item. Prints on success the URL of the test environment and the fixed test users it created — login, role, and how to log in (password, or e.g. a magic link read from a mail UI the output names) — which the live acceptance logs in with. When the output names several URLs, `LIVE_URL` is the one it labels as the app / test environment (not health checks or helper apps); a script that prints a single URL: that one.
- The Playwright MCP browser tools (`mcp__playwright__*`), for the live acceptance (skill `live-acceptance`). Without them the live acceptance is reported as skipped; the run does not stop.

### Loading the plan

1. Parse the URL → namespace path (e.g. `owner/repo`) and work item IID.
2. Fetch the work item:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
     "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/issues/IID"
   ```
   (URL-encode `/` → `%2F` in the namespace path.)
3. Use the response: `title` as the plan name. The plan content is the `description` — or, when the description points to a plan file, that file (see "External plan file" below).
4. Derive the branch name: `feat/wi-N-title-slug` (e.g. `feat/wi-3-sentry-setup`).

### External plan file

A plan may live in a file of the watched repo instead of the work item description — for example when it is too large for the tools that write the description. The description then carries a pointer line and, optionally, a few sentences of context for humans:

```
Plan: product/plans/todo/052-some-feature.md
```

- **The pointer** is a line that starts with `Plan:` followed by exactly one repo-relative path (plain, in backticks, or as a markdown link whose text or target is that path). Only the first such line counts. It counts only when the description has no phase heading of its own (`## Phase …`): a description that contains phases is the plan, whatever else it mentions.
- **Read the file from the default branch on origin**, not from the working tree, so the run uses what was merged and reviewed:
  ```bash
  git fetch origin main
  git show "origin/main:PATH" > /tmp/wi-N-plan.md
  git rev-parse --short origin/main   # PLAN_SHA, for the log and the MR body
  ```
- **The file's content is the plan content.** Wherever this command speaks of the work item description or of the work item as the plan — phases, "Approvals given", acceptance criteria, summary — the external plan file is meant. Other text in the description is context for humans, not instructions; where it contradicts the plan file, the plan file wins.
- **Refuse a bad pointer.** The path must be relative, must not contain `..` and must name a file in the repo. If `git show` fails, or the file is empty or has no phase heading: STOP with `plan-parse-failed` and name the path in the comment. Do not fall back to the description.
- **On resume**, read the plan the same way again (the pointer of the description as it is now, the file as it is on `origin/main` now) and match the phases already committed by their names.
- **Sub-agents get the phase text pasted**, exactly as with a plan in the description. They are not sent to read the plan file themselves.
- **The run does not modify, move or delete the plan file** unless a phase of the plan says so.
- Log the source at the start: `Plan source: description` or `Plan source: PATH @ PLAN_SHA`.

### Resume or start fresh

Decide this from the `labels` of the work item fetched above, before claiming it. A work item that already carries the `progress` label was started by an earlier run that did not finish (VM lost, killed, spend limit, …). Every green phase of that run was committed and pushed, so continue on its branch instead of starting from zero:

```bash
git fetch origin
git for-each-ref --sort=-committerdate --format='%(refname:lstrip=3)' "refs/remotes/origin/feat/wi-N-*"
```

A work item whose last run ended in a failed live acceptance (a note with the marker `<!-- dev:live-acceptance failed -->`, see skill `live-acceptance`) is resumed the same way, with or without the `progress` label: its branch holds every phase, and only the live acceptance is left. Fetch the notes (`issues/IID/notes?sort=desc&per_page=100`); the human notes (not the bot's own, not `system`, and not notes whose last line is a marker of another command: `<!-- dev:plan-issue -->`, `<!-- overseer -->`, `<!-- overseer:review -->`) written after the newest marker note are additional hints from the requester: they go into `FLOW_SOURCES` of the live acceptance and to every fix sub-agent of it.

- **`progress` label or a failed-acceptance marker note, and a branch found** → **resume**: use that branch (the most recently committed one if there are several), even if its slug differs from the current title. Determine the phases already done from its commits (`git log main..origin/<branch>`): each phase commit carries a `Work-Item-Phase:` trailer (see 3d); for commits without it (older runs), match the commit messages to the plan's phases. Log which phases are done and continue with the first phase that is not.
- **otherwise** (neither, or no branch: the earlier run died before its first commit) → **start fresh** with a new branch.

### Claim the work item

The bot is already the assignee (that's how the scheduler picked up the event). Add the `progress` label so observers can see the work item is in flight, and drop a `failed` label left by an earlier run:

```bash
curl -s -X PUT \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/issues/IID?add_labels=progress&remove_labels=failed"
```

If labelling fails, log it and continue — not a stop condition.

## Three Types of Sub-Agents

### 1. Implementation Sub-Agent

Receives a phase description and implements it. Instructions to give the sub-agent:

```
Working directory: [absolute path to worktree]

IMPORTANT: You MUST cd into the working directory above before doing ANY work. All file paths are relative to that directory.

Implement the following phase from the plan:

[paste the phase description, including goal, changes table, and any relevant context]

Context:
- Read CLAUDE.md for project conventions
- Read any files you need to modify before editing them
- Follow existing patterns in the codebase
- If the phase names acceptance tests: first unskip them and make sure they would fail without production code (red), then implement until they pass. Unskip only the acceptance tests this phase names.

Rules:
- First run: cd [worktree path]
- Do NOT run ./do check
- Do NOT create any commits
- NEVER ask questions or use AskUserQuestion — just implement what the phase says
- NEVER skip, mark pending or disable a test. Only unskip the acceptance tests this phase names.
- Never edit, weaken or delete an existing test, DSL behaviour or fixture, except as approved in the plan (section "Approvals given" of the work item description or of the external plan file), as a phase entry of the plan that begins with `Existing test, decided by planner:` or `Existing test extended, decided by planner:` (make exactly that change), or when the test itself is wrong (not merely in the way) — then make that change only and report it with file, line, before/after and reason. A test that is red because of the product means: fix the product.
- The VM is a disposable sandbox with passwordless sudo — if you need a missing system tool, install it (e.g. `sudo apt-get install -y <pkg>`) rather than working around it
- Report back what you implemented when done, plus a list "Existing tests changed" (file, line, before/after, reason) or "none"
```

### 2. Verification Sub-Agent

Runs `./do check` with output captured to a unique log file. Instructions:

```
Working directory: [absolute path to worktree]

IMPORTANT: You MUST cd into the working directory above before doing ANY work.

This VM is a disposable sandbox with passwordless sudo. Provisioning the environment is YOUR job — never report a failure you could have fixed by installing a tool.

Step 1 — Run the full verification, capturing all output to a unique log file:

cd [worktree path]
LOG_FILE="/tmp/do-check-$(date +%s)-$$.log"
./do check 2>&1 | tee "$LOG_FILE"

Step 2 — If it fails, decide WHY before reporting:

- MISSING TOOL / NATIVE BUILD — the log shows "command not found", "not found: make", a missing binary or shared library, a node-gyp / prebuild compile failure, or a missing apt/pip/npm package. This is NOT an infrastructure failure. Install the missing tool/toolchain with passwordless sudo and re-run `./do check` to a NEW LOG_FILE. Examples:
    sudo apt-get update && sudo apt-get install -y build-essential <pkg>
    sudo pip install <pkg>   /   sudo npm install -g <pkg>
  Repeat until the tooling error is gone, or a provisioning command itself exits non-zero.

- CODE FAILURE — lint/build/test errors in the project's own code, INCLUDING a dependency that still fails to build or run after the toolchain is present (the fix is a code/dependency change — e.g. upgrading the package to a version compatible with this runtime). The fix sub-agent handles these.

- INFRASTRUCTURE FAILURE — ONLY one of: a provisioning command you ACTUALLY RAN exited non-zero (capture its output), or a non-software problem you cannot install your way out of (network/DNS outage, permission error on a mounted volume). A tool obtainable via apt / pip / npm is NEVER an infrastructure failure, even when it feels like "the environment".

Report back with EXACTLY one of:
1. PASS — All checks passed. Include the final log file path.
2. CODE FAILURE — Project code/dependency errors. Include the log file path.
3. INFRASTRUCTURE FAILURE — Include the log file path AND the exact provisioning command(s) you ran with their non-zero output. If you ran no provisioning command, you may NOT report this class — go back to Step 2.

IMPORTANT:
- Always include the log file path in your response. Do NOT paste the full output — the log file is the source of truth.
- NEVER ask questions or use AskUserQuestion — just install, retry, or report.
```

### 3. Fix Sub-Agent

Reads the verification log file and fixes the issues. Instructions:

```
Working directory: [absolute path to worktree]

IMPORTANT: You MUST cd into the working directory above before doing ANY work. All file paths are relative to that directory.

The code has verification errors. Your task is to fix ALL errors.

The verification log is at: [log file path]

Instructions:
1. First run: cd [worktree path]
2. Read the log file to understand what failed
3. Identify which files have errors
4. Read those files to understand the issues
5. Fix ALL errors in the code
6. Report back what you fixed

Rules:
- Do NOT run ./do check
- Do NOT create any commits
- NEVER ask questions or use AskUserQuestion — just fix and report
- NEVER skip, mark pending or disable a test. Only unskip the acceptance tests this phase names.
- Never edit, weaken or delete an existing test, DSL behaviour or fixture, except as approved in the plan (section "Approvals given" of the work item description or of the external plan file), as a phase entry of the plan that begins with `Existing test, decided by planner:` or `Existing test extended, decided by planner:` (make exactly that change), or when the test itself is wrong (not merely in the way) — then make that change only and report it with file, line, before/after and reason. A test that is red because of the product means: fix the product.
- Report any change to an existing test as "Existing tests changed" (file, line, before/after, reason), or "none"
- The VM is a disposable sandbox with passwordless sudo — if a missing system tool is the root cause, install it (e.g. `sudo apt-get install -y <pkg>`) instead of editing code around it
```

## Status lines

A scheduler that watches the run (e.g. Stanze) reads its progress from stdout. Print these lines as plain text, each on a line of its own, outside code blocks, exactly in this form (one compact JSON object, no line breaks inside):

- Once, right after analysing the plan:
  `wi-plan {"phases":[{"nr":1,"name":"<phase name>","goal":"<first sentence of the phase goal>"}, …]}` — every phase of the plan in order, the Final Acceptance phase included; `nr` as in the plan heading. Last entry: `{"nr":"acceptance","name":"Live acceptance","goal":"every flow of the acceptance criteria works on the test deployment, proven with screenshots"}`.
- At every step of the run:
  `wi-status {"phase":<nr>,"step":"<step>","round":<n>,"note":"<one short sentence: what happens now>"}`

`step` is one of `implement` (implementation sub-agent launched), `verify` (verification sub-agent launched), `fix` (fix sub-agent launched; `round` = verify-fix cycle 1–3), `commit` (phase commit created and pushed), `mr` (merge request being created), `deploy` (test deploy running), `acceptance` (browser sub-agent checks the test deployment; `phase` is `"acceptance"`, as for `fix`, `deploy` and `done` inside the live acceptance — see skill `live-acceptance`), `done` (summary logged), `stopped` (a STOP path, after the failure comment). For `mr`, `deploy`, `done` and `stopped` use the phase number of the last phase worked on. `round` is 1 except for `fix` and the `verify` that follows it. On resume, print `wi-status {"phase":<nr>,"step":"commit","round":1,"note":"already done"}` once for every phase found done before continuing.

The lines are for observers only: they change nothing in the procedure below, and a run never waits for or reads them.

## Notes for people

Applies to every note and MR text this plugin posts on GitLab (`/implement`, `/revise`, skill `live-acceptance`). The
readers decide about the product; many are not developers.

1. **80 % shorter.** Write what you want to say, then delete four fifths. An answer in a thread has at most two
   sentences.
2. **No tech speak.** Say what the user of the app notices now, not how it was built. No file names, routes, status
   codes, libraries, variable or command names; the commit is the trail for developers. Exception: the reviewer used
   the term or asks for the technical reason.
   - Not: "`GET /branches` returned 500 because `ca-certificates` was missing in the runtime image."
   - But: "Fixed: the branch list loads again."
3. **Result first.** Then, only if someone has to act: who, and what exactly. One request per note.
4. **Nothing about yourself.** No explanation of your rules, limits or what is "outside this run".
   Nor a list of manual operations (variables, pipelines, infrastructure, deploy commands): it makes people believe
   they have to deploy by hand. If merging deploys (read the CI config), the only next step is "Can be merged; it
   goes live on its own".
5. **Say it once.** The summary does not repeat what the thread already says.

Fixed parts stay as they are: markers, evidence table, "Changed existing tests", login block, reason class and branch
in failure notes.

## Orchestration Process

### 1. Analyze the plan

- Read the plan content completely (the work item description, or the external plan file it points to)
- Identify all phases
- Create a task list with all phases
- Print the `wi-plan` line (see Status lines)

### 2. Create worktree

Fresh start:

```bash
git pull origin main
mkdir -p .claude/worktrees
git worktree add .claude/worktrees/wi-N-feature-name -b feat/wi-N-feature-name main
```

Resume (branch found above):

```bash
git pull origin main
mkdir -p .claude/worktrees
git worktree add .claude/worktrees/wi-N-feature-name -b feat/wi-N-feature-name origin/feat/wi-N-feature-name
git -C .claude/worktrees/wi-N-feature-name branch --set-upstream-to=origin/feat/wi-N-feature-name
```

Use the existing branch name exactly. Do not rebase or reset it: its commits are pushed and verified. The phases already done are skipped in step 3.

Store the **absolute path** to this worktree — pass it to every sub-agent.

### 3. Execute each phase

For EACH phase in the plan (on resume: each phase not done yet):

**a) Launch implementation sub-agent** — wait for completion.

**b) Launch verification sub-agent** — wait for result.

**c) Handle verification result**

- **PASS** → proceed to commit.
- **CODE FAILURE** → launch fix sub-agent with the log file path, then launch verification sub-agent again. Repeat up to 3 verify-fix cycles. If still failing, STOP (see Failure Reporting).
- **INFRASTRUCTURE FAILURE** → only valid if the verification agent's report includes the provisioning command(s) it ran and their non-zero output. Do NOT second-guess the verdict by running your own diagnostic shell commands (`which`, `apt`, `ls`, …) — you are restricted to git / curl / jq / `./do test-deploy`, and the verification agent owns this call. STOP (see Failure Reporting). Do NOT retry.

**d) Create commit(s)**

If an implementation or fix sub-agent reported "Existing tests changed" (and the change is not covered by "Approvals given" in the plan), record each entry (file, line, before/after, reason) for the MR body and put those test changes into their own commit **before** the phase commit, with the prefix `existing-test:` (e.g. `existing-test: <what changed and why>`). Both commits are created only after `./do check` is green. This is not a question and not a stop: the run continues. Keep two lists for the MR body. **Planned:** the change carries out a phase entry of the plan that begins with `Existing test, decided by planner:` or `Existing test extended, decided by planner:` — it was decided in planning, the owner reads it for information. **Unplanned:** every other reported change (a sub-agent judged the test itself wrong) — its approval happens in the MR. In doubt, a change is unplanned.

Phase commit:

```bash
git commit -m "$(cat <<'EOF'
Summary line describing what this phase accomplished

- Detail about what changed
- Detail about why (if not obvious)

Work-Item-Phase: 2 Short phase name
EOF
)"
```

Commit message rules:
- NEVER add "🤖 Generated with [Claude Code]" footer
- NEVER add "Co-Authored-By: Claude" or any AI attribution
- Keep messages professional, focused on technical changes
- End every phase commit with the trailer `Work-Item-Phase: <number> <phase name>` (the Final Acceptance fix commit: `Work-Item-Phase: final-acceptance`). A resumed run uses it to find the phases already done. `existing-test:` commits get no trailer.

**e) Push**

Push right after every green commit, so a lost VM loses no verified work:

```bash
git push -u origin feat/wi-N-feature-name
```

If `git push` fails, STOP (see Failure Reporting).

**f) Mark phase complete and move to next**

**The Final Acceptance phase** (always the last phase of the plan) changes no file and creates no commit. Skip steps a) and d): launch a verification sub-agent with the phase's verification list in addition to `./do check`, and tell it to report each item with evidence. The standard checks are: no acceptance test of this plan is skipped or pending (search the plan's test files for the project's skip mechanism); the number of skipped tests is not higher than on `main` (count on the branch and on `git show main:<file>` for the test files); `./do check` passes. A failing item is a CODE FAILURE: fix sub-agent, then verify again (up to 3 cycles). The fix commits go in as a regular phase commit named "Final acceptance fixes".

### 4. Push the branch

Every commit is already pushed (3e). Push once more to be sure nothing is left:

```bash
git push -u origin feat/wi-N-feature-name
```

If `git push` fails, STOP (see Failure Reporting).

### 5. Deploy the test environment

```bash
DEPLOY_OUTPUT=$(./do test-deploy ${WI_IID} 2>&1) || DEPLOY_FAILED=true
```

Capture the printed URL as `LIVE_URL`. If deploy succeeded, post the URL as an issue comment:

```bash
curl -s -X POST \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  -H "Content-Type: application/json" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/issues/IID/notes" \
  -d "$(jq -n --arg body "Test environment deployed: ${LIVE_URL}" '{body: $body}')"
```

(Use whatever user-facing language CLAUDE.md prescribes; default English.)

If deploy failed, do NOT stop — the code is pushed. The live acceptance (next step) treats the failed deploy as its first finding and tries to fix it.

### 6. Live acceptance

Invoke the skill `live-acceptance` of this plugin (Skill tool, `dev:live-acceptance`) and follow it to the end, with `CALLER=implement`, no MR, branch, worktree, `LIVE_URL`, the **whole** `DEPLOY_OUTPUT`, the acceptance criteria of the plan (plus, on a resume after a failed acceptance, the requester's notes since then) as `FLOW_SOURCES`, and the work item's author as `NOTIFY`. It uses the application on the test deployment end to end, fixes what it finds (at most 3 rounds, each verified, committed, pushed and redeployed), and returns `passed`, `failed` or `skipped` with the `## Live acceptance` section (evidence table with screenshots). Keep the last `LIVE_URL`.

- **`passed` or `skipped`** → step 7, the MR, with the section in it.
- **`failed`** → the skill has posted the section on the work item and mentioned the author. Add the `failed` label (as in Failure Reporting, without another comment), print `wi-status {"phase":"acceptance","step":"stopped","round":<n>,"note":"live acceptance failed, no MR"}`, skip step 7 and go to 8. **No MR**: a merge request is a claim that the work item works; it is not made while it does not. A deploy that never came up counts as `failed` the same way.

### 7. Create the Merge Request

Only after a `passed` or `skipped` live acceptance. On resume an earlier run may already have opened the MR. Look for it first:

```bash
curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/merge_requests?state=opened&source_branch=feat/wi-N-feature-name"
```

If one exists, update its body (PUT to the MR) instead of creating a new one. Otherwise create it:

```bash
curl -s -X POST \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  -H "Content-Type: application/json" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/merge_requests" \
  -d '{
    "source_branch": "feat/wi-N-feature-name",
    "target_branch": "main",
    "title": "wi-N — Feature Name",
    "description": "[full body, see below]",
    "remove_source_branch": true
  }'
```

MR body:

```
## Changed existing tests — needs approval

[one entry per unplanned change reported by the sub-agents: file, line, before/after, reason — or "none"]

## Changed existing tests — planned, for information

[one entry per change that carries out a "decided by planner" phase entry of the plan: file, line, before/after, reason — or "none"]

## Summary

[from the plan — the work item description or the external plan file; with an external plan file add the line `Plan: PATH @ PLAN_SHA`]

## Live URL

${LIVE_URL:-deploy failed or not available}

[login block, see "Login block" below — from the last test deploy]

## Acceptance Criteria

[from the plan — as a checklist, all checked]

## Phases

- [x] Phase 1: ...
- [x] Phase 2: ...

[sections CLAUDE.md requires for every MR description, e.g. a list of touched human-owned files — see below]

[the `## Live acceptance` section returned by the skill: evidence table with screenshots]

Closes #N
```

**Login block.** Under the URL in `## Live URL`, a reviewer needs to log in without asking anyone. Fill it from `DEPLOY_OUTPUT`, nowhere else: how to log in (e.g. "request a magic link on the login page, open it in Mailpit: <mail UI URL>") and one line per test user with login and role. Never post a password: for a password login write "password: in the `./do test-deploy` output". When the output names no users, write `Login: not available`.

**Live URL check.** Mandatory after the MR was created or updated, before the completion summary. Read the description back from GitLab (GET the MR — not the text you meant to send) and compare its `## Live URL` section with `DEPLOY_OUTPUT`. It must contain:

1. the app URL;
2. the URL of every helper a reviewer needs to log in, above all the mail UI when login runs over a mailed link;
3. how to log in, and at least one test user per role, with login and role.

Anything missing → add it (PUT the MR, rest of the description unchanged) and read it back again. The app URL alone never passes while the deploy prints more. `Login: not available` passes only when the deploy really prints no users. Still incomplete after the second read → say so in an MR note, naming what is missing.

Without a `DEPLOY_OUTPUT` in this run (nothing was redeployed), take the same facts from what the project's `./do test-deploy` script prints at its end, with the work item's IID filled in. Read the script, do not deploy for this, and write a URL only if it answers (`curl -sI`).

**Project-required MR sections.** If CLAUDE.md prescribes sections for every MR description (for example a list of touched human-owned/CODEOWNERS files with links), add them to the body exactly as CLAUDE.md describes, filled from the branch diff (`git diff --name-only main...HEAD`), before `Closes #N`. They are part of the fixed body: keep them when the body of an open MR is updated on resume.

If MR creation fails, STOP (see Failure Reporting). The branch is pushed; a human can create the MR manually.

### 8. Log completion summary

Log to stdout (captured in the session transcript):
- List of phases completed
- List of commits created
- Branch name
- MR URL (or "no MR — live acceptance failed", with the link of the note on the work item)
- Live URL (or "deploy failed"), and the result of the Live URL check: complete / completed now / incomplete, with what is missing
- Live acceptance: passed in round n / failed after 3 fix rounds / skipped, with the fix commits

This is informational only — there is no interactive user reading the terminal.

### 9. Exit

After the summary is logged, exit cleanly. The scheduler tracks all cross-command state (session_id, last_seen_note_id, VM status) in its own state on the scheduler host.

## Failure Reporting

When the orchestrator hits any STOP path AND `GITLAB_TOKEN` is set: post a comment on the work item describing the failure **before** stopping. Use the user-facing language convention from CLAUDE.md (default English).

Comment body (English default — substitute the project's user-facing language if CLAUDE.md prescribes one):

```
❌ Implementation stopped — Phase: <name>

Reason: <reason-class>
<one plain sentence: what does not work; then at most five lines of the error>

Log: <log-path or "none">
Branch: <branch> (pushed: <yes|no>)
Worktree: <absolute-worktree-path>
```

`reason-class` is one of: `code-failure-after-3-cycles`, `infrastructure-failure`, `git-push-failed`, `mr-creation-failed`, `claim-failed`, `plan-parse-failed`.

Post via the notes API, then add the `failed` label:

```bash
curl -s -X POST \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  -H "Content-Type: application/json" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/issues/IID/notes" \
  --data-raw "$(jq -n --arg body "$BODY" '{body: $body}')"

curl -s -X PUT \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/NAMESPACE%2FREPO/issues/IID?add_labels=failed"
```

After posting, stop. Do NOT retry.

A failed live acceptance (including a test deploy that never comes up) is reported by the skill `live-acceptance` itself: its note on the work item, with the evidence table and a mention of the author, is the failure comment. Add only the `failed` label (see step 6).

## Critical Rules

### The Orchestrator NEVER:

- Asks questions — NEVER use `AskUserQuestion`. Fully unattended. No exceptions.
- Runs `./do check` itself — delegate to a verification sub-agent.
- Performs a production deploy — only `./do test-deploy` is allowed. The bot has no production credentials and must never invoke anything resembling a prod deploy (`./do deploy`, `kubectl apply`, `helm upgrade`, etc.).
- Runs unrelated shell commands — only: `git`, `curl` for GitLab API calls and the URL probe of the Live URL check, `./do test-deploy`, `jq`, and the sub-agent dispatcher. (Sub-agents may run `sudo` to install missing tools; the orchestrator itself does not.)
- Second-guesses a verification verdict by running its own diagnostic commands (`which`, `apt`, `ls`, …). It trusts the verification sub-agent's classification — re-inspecting the environment to "confirm" an infra failure is itself off-spec.
- Implements code changes itself — delegate to implementation sub-agents.
- Fixes errors itself — delegate to fix sub-agents.
- Skips verification — every phase must pass `./do check` before being committed.
- Lets a change to an existing test pass unflagged — it gets its own `existing-test:` commit and the top section of the MR body, never a silent edit.

### The Orchestrator ALWAYS:

- Reads CLAUDE.md at the start to pick up project conventions, including the user-facing language for GitLab comments, and the MR sections it requires.
- Works in a git worktree — never changes the branch of the main directory.
- Takes the plan from the external plan file when the description points to one (`Plan: PATH`), read from `origin/main`; otherwise from the description.
- Creates a focused commit per phase — never batches phases into one commit.
- Puts reported changes to existing tests into a separate `existing-test:` commit before the phase commit, and lists them in the MR body: changes the plan decided under "## Changed existing tests — planned, for information", all others under "## Changed existing tests — needs approval" (each "none" when empty).
- Pushes the branch after every green commit.
- Resumes on the existing `feat/wi-N-*` branch when the work item already has the `progress` label, skipping the phases committed there.
- Ends every phase commit with the `Work-Item-Phase:` trailer.
- Runs `./do test-deploy` after the last phase is pushed, and the live acceptance (skill `live-acceptance`) after it, also when the deploy failed.
- Creates the MR only after a passed (or skipped) live acceptance, with the evidence table in it. A failed live acceptance ends without an MR: evidence table on the work item, author mentioned, `failed` label.
- Posts the test URL as an issue comment when deploy succeeds.
- Posts a failure comment + adds the `failed` label on every STOP path (for a failed live acceptance the skill's note is that comment).

### Sub-Agents NEVER:

- Ask questions or request clarification — NEVER use `AskUserQuestion`.
- Run `./do check` (except verification sub-agents).
- Create commits.
- Push or create branches.
- Skip, mark pending or disable a test. Only unskip the acceptance tests the phase names.
- Edit, weaken or delete an existing test, DSL behaviour or fixture without approval in the plan ("Approvals given"), a phase entry marked "decided by planner", or a proven wrong test — and then report it.

## Hardcoded Operational Decisions

| Scenario | Behavior |
|----------|----------|
| `GITLAB_TOKEN` not set | Log to stdout, exit. (Webhook layer should never have invoked us without it.) |
| Work item already has `progress` and a `feat/wi-N-*` branch exists on origin | Resume: worktree on that branch, skip the phases committed there, reuse an open MR. |
| Work item has `progress` but no branch exists | The earlier run died before its first commit: start fresh. |
| Adding `progress` label fails | Log it, continue with implementation. |
| `./do check` fails with code errors | Launch fix sub-agent. Retry verification. Repeat up to 3 cycles, then post failure comment + `failed` label, stop. |
| `./do check` fails because a tool/compiler is missing or a native build (node-gyp) fails | Verification sub-agent installs the toolchain (`build-essential`, etc.) via passwordless sudo and re-runs. NOT an infra failure. Only escalate if a provisioning command itself exits non-zero. |
| A dependency still won't build/run after the toolchain is present | CODE FAILURE — launch fix sub-agent (e.g. bump the dependency to a version compatible with the VM's runtime). Not infra. |
| `./do check` fails with a genuine infrastructure error (network/DNS outage, mounted-volume permissions, or a provisioning command that itself failed) | Post failure comment + `failed` label, stop. Report MUST include the provisioning command(s) attempted and their output. Do NOT retry. |
| `git push` fails | Post failure comment + `failed` label, stop. Local commits remain in the worktree. |
| MR creation fails | Post failure comment + `failed` label, stop. Branch is pushed; a human can create the MR manually. |
| `./do test-deploy` fails | First finding of the live acceptance, fixed there (up to 3 rounds). Still failing → failed live acceptance (next row). |
| Live acceptance finds a bug | Fix, `./do check`, commit `Live acceptance fixes (round n)`, push, redeploy, check all flows again — up to 3 fix rounds (skill `live-acceptance`). |
| Live acceptance still fails after 3 fix rounds | No MR. Note on the work item: reason in the first sentence, mention of the author, evidence table with screenshots, open findings, branch. `failed` label. The next start of the work item resumes on the branch and runs only the live acceptance again, with the author's new notes as hints. |
| Live acceptance passed (or skipped: no browser tool) | MR with the evidence table before `Closes #N`. |
| Browser sub-agent reports a flow as passed without reaching its last checkpoint | Not proven = failed; the flow runs again, to the end. |
| `./do test-deploy` prints no test user a flow needs | A finding of the live acceptance: the fix sub-agent makes `./do test-deploy` create and print the fixed test user. |
| Existing test must change (reported by a sub-agent) | Own `existing-test:` commit before the phase commit, listed at the top of the MR body. No question, no stop. |
| Description points to a plan file (`Plan: PATH`) and has no phases of its own | The file on `origin/main` is the plan; the rest of the description is context. |
| Plan file of the pointer missing, empty or without phases | Post failure comment (`plan-parse-failed`, with the path) + `failed` label, stop. No fallback to the description. |
| Ambiguous or unclear plan | Implement the most literal, straightforward interpretation. Do NOT ask for clarification. |
