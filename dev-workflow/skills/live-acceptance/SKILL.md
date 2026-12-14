---
name: live-acceptance
description: Final loop of /implement and /revise. A browser sub-agent logs in on the test deployment, walks every user flow of the acceptance criteria itself through the Playwright MCP browser tools, proves each checkpoint with a screenshot, and every bug it finds is fixed, verified, pushed and redeployed until all flows pass (at most 3 fix rounds). Use only when /implement or /revise tells you to.
---

# Live Acceptance Skill

## Purpose

`./do check` proves the code builds and the tests pass. It does not prove that a user can do on the deployed test
environment what the work item promised. This loop does: after the test deploy, a sub-agent operates a real browser on
`LIVE_URL`, exactly like a user, through every flow of the acceptance criteria. What it finds is fixed before a human
looks at the MR. The result — passed or failed — always lands in the MR, with screenshots.

`/implement` and `/revise` run this same loop. Do not shorten it in either.

## Input (from the calling command)

| Name | Content |
|---|---|
| `CALLER` | `implement` or `revise` |
| `PROJECT`, `MR_IID`, `BRANCH`, `WI_IID` | as in the caller (`WI_IID` may be empty for `revise`) |
| `WORKTREE` | absolute worktree path on `BRANCH` |
| `LIVE_URL` | URL printed by `./do test-deploy`, empty if the deploy failed |
| `DEPLOY_OUTPUT` | the **whole** output of `./do test-deploy` (stdout and stderr) |
| `FLOW_SOURCES` | `implement`: the acceptance criteria of the plan. `revise`: the acceptance criteria of the work item (plan content as `/implement` loads it, from `origin/main`) **plus** the review notes of this round. Without `WI_IID`: only the review notes |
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
session, do not improvise: write the MR section (below) with result `skipped — no browser tool on this machine`, print
`wi-status {"phase":"acceptance","step":"stopped","round":1,"note":"no browser tool"}` and return `skipped` to the
caller. This is not a STOP of the caller.

## 1. Flows

From `FLOW_SOURCES` write the list of flows. One flow per user goal (not per sentence). Each flow has:

- `name` — short, in `LANG`;
- `user` — which test user from `DEPLOY_OUTPUT` (or "anonymous");
- `steps` — what the user does, in order;
- `checkpoints` — after which step, what must be visible or true. A checkpoint is concrete ("the list shows the new
  entry 'Test 1' with today's date"), never "works".

For `revise`: every review note of the round that changes behaviour becomes a flow or a checkpoint in an existing flow,
and **all** acceptance flows of the work item stay in the list. The point is to catch the bug nobody commented on.

## 2. Browser sub-agent

Launch one **Browser Sub-Agent** per round with this prompt (fill in the flows):

```
You are checking a test deployment like a human tester. Operate the browser yourself with the Playwright MCP tools
(navigate, snapshot, click, type, select, press keys, take screenshots). Do NOT write or run scripts of any kind — no
Playwright/Puppeteer/Selenium code, no curl or fetch as a replacement for the browser, no test files. You use the
browser, step by step, and look at what it shows.

Base URL: <LIVE_URL>  — never open any other host except the redirects the app itself makes (login provider etc.)
and helper UIs the deploy output names for logging in (e.g. a mail UI with magic links).
Test users (from the deploy output): <login + role + password or way to log in, per user>

For each flow: start from a fresh page (navigate to the base URL; log out or use a fresh login when the user changes).
Do the steps. At every checkpoint: take a snapshot, compare with the expected result, take a screenshot with a
filename `r<round>-<flow-nr>-<checkpoint-nr>.png`. On the first deviation in a flow: take a screenshot, read the
console messages and the failed network requests, then continue with the next flow.

You change no file, run no ./do command, make no commit. You only report.

Report, per flow:
  FLOW <nr> <name>: PASS | FAIL
  - checkpoint <nr>: expected … / observed … / screenshot <path as returned by the tool>
  - on FAIL: the step that failed, console errors, failed requests (method, URL, status) — short excerpts
End with one line: RESULT: ALL PASS | <n> FLOW(S) FAILED
```

Print `wi-status {"phase":"acceptance","step":"acceptance","round":<n>,"note":"<n> flows on the test deployment"}`
when it starts.

A deploy that failed (`LIVE_URL` empty) is the first finding: skip the browser sub-agent in that round and go to 3
with the deploy error from `DEPLOY_OUTPUT`.

## 3. Fix loop

All flows pass → go to 4 with result `passed`.

Otherwise, round `n` (1–3):

1. **Fix Sub-Agent** (as in `/implement`, same rules about tests, sudo and "never ask") with: the failed flows, the
   expected and observed results, the screenshot paths (it can read them), console errors, failed requests, or the
   deploy error. It fixes the cause in `WORKTREE`, not the symptom. Print `wi-status
   {"phase":"acceptance","step":"fix","round":<n>,"note":"<one sentence>"}`.
2. **Verification Sub-Agent** (as in `/implement`): `./do check` must pass. CODE FAILURE → Fix Sub-Agent with the log,
   up to 3 cycles within this round; still red → result `failed` (go to 4, the red check is the finding).
3. Changes to existing tests: own `existing-test:` commit first, listed as the caller lists them.
4. Commit `Live acceptance fixes (round <n>)` with the trailer `Work-Item-Phase: live-acceptance`, plain
   `git push origin "$BRANCH"` (never force). Push rejected → result `failed`, finding "push rejected".
5. `./do test-deploy <WI_IID>` again, new `LIVE_URL` and `DEPLOY_OUTPUT`. Print `wi-status
   {"phase":"acceptance","step":"deploy","round":<n>,"note":"redeploy after fix"}`.
6. Browser sub-agent again with **all** flows (step 2), round `n+1`.

After the third fix round the browser check runs once more. Still a failed flow → result `failed`.

## 4. Evidence in the MR

Upload every screenshot of the last browser round (all of them on `passed`; on `failed` those of the failed flows and
one per passed flow):

```bash
curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" -F "file=@<path>" \
  "https://gitlab.com/api/v4/projects/PROJECT/uploads"
```

Use the `markdown` field of the answer. Then write the section, in `LANG`:

```
## Live acceptance

Result: ✅ passed in round <n> | ❌ failed after 3 fix rounds | ⏭️ skipped — <reason>
Test deployment: <LIVE_URL>

| Flow | User | Result | Evidence |
|---|---|---|---|
| <name> | <role/login> | ✅ / ❌ <observed, one line> | <markdown of the screenshots> |

Fix rounds: <n> (commits <short shas>) | none
```

On `failed` add the open finding below the table: flow, step, expected, observed, console/network excerpt.

- `implement`: put the section into the MR description directly before `Closes #N` (replace an older `## Live
  acceptance` section; keep every other section). On `failed` also post an MR note `❌ Live acceptance failed after 3
  fix rounds: <flow> — <observed>. Details in the MR description.` Do **not** add the `failed` label: the MR exists,
  and a review comment starts `/revise`.
- `revise`: put the section into the summary note of the round (instead of the deploy line) and replace the
  `## Live acceptance` section in the MR description the same way. Every note carries the `<!-- dev:revise -->`
  marker.

Print `wi-status {"phase":"acceptance","step":"done","round":<n>,"note":"passed | failed | skipped"}` and return the
result to the caller.

## Rules

- The browser sub-agent operates the browser itself. No scripts, no generated test code, nothing committed from it.
- Every round checks **all** flows, not only the one that failed before.
- At most 3 fix rounds. Then the result is `failed`, visibly, in the MR.
- Only `./do test-deploy`, never a production deploy, never another host than `LIVE_URL` and the login helpers the
  deploy output names.
- Credentials only from `DEPLOY_OUTPUT`; never a password in a GitLab note or the MR.
- The MR is never held back: `implement` has created it before this loop starts.
