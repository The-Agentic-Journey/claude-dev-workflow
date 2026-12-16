---
name: live-acceptance
description: Final loop of /implement and /revise. A browser sub-agent logs in on the test deployment and uses the application like a real user — every flow of the acceptance criteria end to end, through to the effect, with a cross-check from every affected role — through the Playwright MCP browser tools, and proves each checkpoint with a screenshot. Every bug it finds is fixed, verified, pushed and redeployed until all flows pass (at most 3 fix rounds). Use only when /implement or /revise tells you to.
---

# Live Acceptance Skill

## Purpose

`./do check` proves the code builds and the tests pass. It does not prove that a user can do on the deployed test
environment what the work item promised. This loop does: after the test deploy, a sub-agent uses the application on
`LIVE_URL` like a real user who needs the result — not a glance at whether the new control is visible, but the whole
way through to the effect, from every role the change affects. What it finds is fixed before a human looks at it.

The result decides what happens next in `/implement`: passed → the MR is opened, with the evidence table in it;
failed → no MR, the evidence table goes onto the work item and the requester is mentioned. `/revise` (the MR exists)
puts it into the MR either way.

`/implement` and `/revise` run this same loop. Do not shorten it in either.

## Input (from the calling command)

| Name | Content |
|---|---|
| `CALLER` | `implement` or `revise` |
| `PROJECT`, `BRANCH`, `WI_IID` | as in the caller (`WI_IID` may be empty for `revise`) |
| `MR_IID` | `revise`: the MR. `implement`: empty — the MR is opened only after a passed acceptance |
| `WORKTREE` | absolute worktree path on `BRANCH` |
| `LIVE_URL` | URL printed by `./do test-deploy`, empty if the deploy failed |
| `DEPLOY_OUTPUT` | the **whole** output of `./do test-deploy` (stdout and stderr) |
| `FLOW_SOURCES` | `implement`: the acceptance criteria of the plan, plus the human notes on the work item after an earlier failed acceptance (resume). `revise`: the acceptance criteria of the work item (plan content as `/implement` loads it, from `origin/main`) **plus** the review notes of this round. Without `WI_IID`: only the review notes |
| `NOTIFY` | `implement`: the work item's author. `revise`: the authors of the review notes of this round. Usernames, for an `@` mention. Never the bot itself (`GET /user` gives the token's own username); if that leaves nobody, the person CLAUDE.md names for notifications, else nobody |
| `LANG` | user-facing language for GitLab from CLAUDE.md (default English) |

## Test users

`./do test-deploy` creates fixed test users and prints them together with the URL: login (name or e-mail), role, and
how to log in — a password, or a passwordless way the output describes (e.g. request a magic link on the login page
and open it from the mail UI whose URL the output names; the browser sub-agent does that itself). Take the
credentials and the way to log in from `DEPLOY_OUTPUT`, nowhere else. Never invent users, never register new ones unless a flow
itself is about registration, never use any other credential on the machine.

If a flow needs a login and `DEPLOY_OUTPUT` contains no test user for it, that is a **finding** like any bug: the fix
sub-agent makes `./do test-deploy` create and print the fixed test user (see the project's `./do` and seed data).

Never post a password to GitLab. In notes and the MR, name the user by role or login only.

## Precondition: the browser tool

The browser sub-agent needs the Playwright MCP tools (`mcp__playwright__browser_navigate`, `…_click`, `…_type`,
`…_snapshot`, `…_take_screenshot`, `…_console_messages`, `…_network_requests`, …). If they are not available in this
session, do not improvise: return `skipped` with the section (step 4, result `skipped — no browser tool on this
machine`), print `wi-status {"phase":"acceptance","step":"stopped","round":1,"note":"no browser tool"}`. A missing tool
is a machine problem, not a verdict on the work: the caller goes on as on `passed` and the section says `skipped`.

## 1. Flows: end to end, not at a glance

From `FLOW_SOURCES` write the list of flows. One flow per user goal (not per sentence). Each flow has:

- `name` — short, in `LANG`, naming the effect ("Branch override is loaded AND takes effect in a new chat");
- `criterion` — which acceptance criterion (or review note) it proves;
- `users` — which test users from `DEPLOY_OUTPUT` (or "anonymous"), in the order they act;
- `steps` — what the users do, in order;
- `checkpoints` — after which step, what must be visible or true. Concrete ("the list shows the new entry 'Test 1'
  with today's date"), never "works".

Rules for the flows — a flow that breaks one is too shallow; extend it before the browser round starts:

1. **Through to the effect.** A flow does what the user came to do and checks the result where the user would meet it
   later: after saving, reload the page or open it fresh; then the list, the detail page, the chat, the generated
   document, the mail in the mail UI, the export. "The new button/dropdown/field is visible" is a step, never the last
   checkpoint. Choose the value, press the button, save — and prove what it changed.
2. **Every role the change touches.** If one role changes something that another role sees or must not see, the flow
   logs in as the other role and checks it (the admin's override is active for the admin, the therapist sees nothing
   of it).
3. **Every case a user can reach, named or not.** Each state the criterion lists gets its checkpoint. On top, for
   every input, list, upload or selection the change adds or alters, try what the criterion does **not** mention:
   - a second, clearly different value. If the list comes from real data (branches, customers, files), pick an entry
     that differs in kind from the one in the criterion (an old one, one without the expected content);
   - a value that cannot work: empty, missing content, wrong format, no permission, whichever the screen allows;
   - the action twice, and once more after a reload.
   Expected every time: it works, or the user reads in plain words what is wrong and can go on. A 5xx, a raw error
   text, an endless spinner or no reaction is a **finding**, even if no criterion mentions the case. Example: "Load
   from branch" was only checked with a branch that had the files; every branch without them answered HTTP 500.
4. **The neighbourhood.** For every screen or endpoint the branch changed (`git diff --name-only origin/main...HEAD`
   in `WORKTREE`) that no flow covers yet: one short flow through its main path, so a side effect does not slip
   through.
5. **Coverage check.** Every acceptance criterion maps to at least one flow. Before launching the browser round, ask
   for each flow: "If this flow passes, has a real user certainly got what the criterion promises?" If not, extend it.

For `revise`: every review note of the round that changes behaviour becomes a flow or a checkpoint in an existing flow,
and **all** acceptance flows of the work item stay in the list. The point is to catch the bug nobody commented on.

## 2. Browser sub-agent

Launch one **Browser Sub-Agent** per round with this prompt (fill in the flows):

```
You are checking a test deployment like a demanding human tester who needs the feature to actually work. Operate the
browser yourself with the Playwright MCP tools (navigate, snapshot, click, type, select, press keys, take
screenshots). Do NOT write or run scripts of any kind — no Playwright/Puppeteer/Selenium code, no curl or fetch as a
replacement for the browser, no test files. You use the browser, step by step, and look at what it shows.

Base URL: <LIVE_URL>  — never open any other host except the redirects the app itself makes (login provider etc.)
and helper UIs the deploy output names for logging in (e.g. a mail UI with magic links).
Test users (from the deploy output): <login + role + password or way to log in, per user>

For each flow: start from a fresh page (navigate to the base URL; log out or use a fresh login when the user changes).
Do every step to its end — choose, type, submit, save, wait for the result. Seeing that a control exists is not a
step done. At every checkpoint: take a snapshot, compare with the expected result, take a screenshot with a filename
`r<round>-<flow-nr>-<checkpoint-nr>.png`. A checkpoint passes only if you saw the expected result yourself in the
page; if you could not reach it, it fails. After the planned steps of a flow, explore for up to ten more actions: use
the changed screen the way an impatient or careless user would (other entries of the list, empty input, double click,
back button, reload), and report every error, dead end or misleading message, with a screenshot. On the first deviation in a flow: take a screenshot, read the console
messages and the failed network requests, then continue with the next flow. If something looks wrong that no
checkpoint asks about (an error toast, a 500 in the network log, broken layout, wrong data), report it too.

You change no file, run no ./do command, make no commit. You only report.

Report, per flow:
  FLOW <nr> <name>: PASS | FAIL
  - checkpoint <nr>: expected … / observed … / screenshot <path as returned by the tool>
  - on FAIL: the step that failed, console errors, failed requests (method, URL, status) — short excerpts
  - explored: <what you tried beyond the steps> → <what happened>
  - other observations: …
End with one line: RESULT: ALL PASS | <n> FLOW(S) FAILED
```

Print `wi-status {"phase":"acceptance","step":"acceptance","round":<n>,"note":"<n> flows on the test deployment"}`
when it starts.

**Read the report critically.** A flow counts as passed only if every checkpoint has an observed result that matches
and a screenshot. A PASS with a checkpoint skipped, observed "not checked", or a flow ended before its last
checkpoint is a FAIL ("not proven"), and so is a flow on a changed screen without an `explored` line. An "explored" or
"other observation" that shows a bug (error, 500, wrong data) is a finding
even in a passed flow.

A deploy that failed (`LIVE_URL` empty) is the first finding: skip the browser sub-agent in that round and go to 3
with the deploy error from `DEPLOY_OUTPUT`.

## 3. Fix loop

All flows pass and no finding is open → go to 4 with result `passed`.

Otherwise, round `n` (1–3):

1. **Fix Sub-Agent** (as in `/implement`, same rules about tests, sudo and "never ask") with: the failed flows, the
   expected and observed results, the screenshot paths (it can read them), console errors, failed requests, or the
   deploy error. It fixes the cause in `WORKTREE`, not the symptom. A flow that failed as "not proven" because the
   browser agent stopped early is not a code finding: run it again in the next browser round, with the instruction to
   go through to the end. Print `wi-status {"phase":"acceptance","step":"fix","round":<n>,"note":"<one sentence>"}`.
2. **Verification Sub-Agent** (as in `/implement`): `./do check` must pass. CODE FAILURE → Fix Sub-Agent with the log,
   up to 3 cycles within this round; still red → result `failed` (go to 4, the red check is the finding).
3. Changes to existing tests: own `existing-test:` commit first, listed as the caller lists them.
4. Commit `Live acceptance fixes (round <n>)` with the trailer `Work-Item-Phase: live-acceptance`, plain
   `git push origin "$BRANCH"` (never force). Push rejected → result `failed`, finding "push rejected".
5. `./do test-deploy <WI_IID>` again, new `LIVE_URL` and `DEPLOY_OUTPUT`. Print `wi-status
   {"phase":"acceptance","step":"deploy","round":<n>,"note":"redeploy after fix"}`.
6. Browser sub-agent again with **all** flows (step 2), round `n+1`.

After the third fix round the browser check runs once more. Still a failed flow → result `failed`.

## 4. Evidence

Upload every screenshot of the last browser round (all of them on `passed`; on `failed` those of the failed flows and
one per passed flow):

```bash
curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" -F "file=@<path>" \
  "https://gitlab.com/api/v4/projects/PROJECT/uploads"
```

Use the `markdown` field of the answer. Then write the section, in `LANG`, following `/implement` § Notes for people
(one short line per table cell, in the words of a user):

```
## Live acceptance

Result: ✅ passed in round <n> | ❌ failed after 3 fix rounds | ⏭️ skipped — <reason>
Test deployment: <LIVE_URL>

| Flow | Criterion | User | Result | Evidence |
|---|---|---|---|---|
| <name> | <criterion, short> | <roles/logins> | ✅ / ❌ <what was done and observed, one or two lines> | <markdown of the screenshots> |

Fix rounds: <n> (commits <short shas>) | none
```

On `failed` add the open findings below the table: flow, step, expected, observed, console/network excerpt.

Where it goes:

- `implement`, `passed` or `skipped`: return the section to the caller. It opens the MR with the section in the
  description, directly before `Closes #N`.
- `implement`, `failed`: **no MR.** Post a note on the work item (`issues/<WI_IID>/notes`) whose first line is one
  sentence — observers show it as the reason:

  ```
  ❌ Live acceptance failed after 3 fix rounds: <flow> — <observed, short>.

  @<NOTIFY> please take a look.

  <the section>

  Branch: <BRANCH> (pushed). Answer here with hints and start the work item again: the next run continues on this
  branch, takes your notes into the flows and runs the live acceptance again.

  <!-- dev:live-acceptance failed -->
  ```

  The caller then adds the `failed` label and ends without an MR.
- `revise`: put the section into the summary note of the round (instead of the deploy line) and replace the
  `## Live acceptance` section in the MR description (keep every other section). On `failed` the summary note starts
  with `❌ Live acceptance failed after 3 fix rounds: <flow> — <observed>.` and mentions `@<NOTIFY>`. Every note
  carries the `<!-- dev:revise -->` marker. No label.

Print `wi-status {"phase":"acceptance","step":"done","round":<n>,"note":"passed | failed | skipped"}` and return the
result (and for `implement` the section) to the caller.

## Rules

- The browser sub-agent operates the browser itself. No scripts, no generated test code, nothing committed from it.
- Flows go through to the effect and cross-check every affected role. "Is visible" never closes a flow.
- Flows also try what no criterion mentions: a different value, one that cannot work, the action twice. A server error
  is always a finding.
- Every round checks **all** flows, not only the one that failed before.
- At most 3 fix rounds. Then the result is `failed`, visibly: on the work item with a mention (`implement`), in the MR
  with a mention (`revise`).
- Only `./do test-deploy`, never a production deploy, never another host than `LIVE_URL` and the login helpers the
  deploy output names.
- Credentials only from `DEPLOY_OUTPUT`; never a password in a GitLab note or the MR.
