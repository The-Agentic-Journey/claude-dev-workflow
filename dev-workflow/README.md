# Dev Workflow Plugin

A structured development methodology for Claude Code projects. Provides DDD documentation, architecture decision records, phased feature plans, and orchestrated implementation with mandatory verification.

## The Methodology

Every project using this plugin follows the same workflow:

1. **Plan** — Describe what you want to build. `/plan` creates a phased implementation plan that includes DDD documentation updates, architecture decision records, and code changes.
2. **Implement** — `/implement` executes the plan phase by phase, delegating work to sub-agents, verifying with `./do check` after each phase, and creating focused commits.
3. **Verify** — `./do check` must pass before every commit. No exceptions.

### Domain-Driven Design

Projects maintain living DDD documentation:
- **Glossary** (`product/DDD/glossary.md`) — Shared vocabulary for the domain
- **Context Map** (`product/DDD/context-map.md`) — Bounded contexts and their relationships
- **Context Documents** (`product/DDD/contexts/`) — Detailed documentation per bounded context

DDD updates are included as phases within feature plans, not as separate manual steps.

### Architecture Decision Records

Significant technical decisions are recorded in `product/ADR/`. When `/plan` identifies an architectural decision, it includes an ADR phase in the plan. ADRs capture the context, decision, rationale, and consequences.

### Phased Plans

Plans live in `product/plans/todo/` (pending) and `product/plans/done/` (completed). Each plan breaks work into phases with specific file changes and verification steps.

## Commands

### `/bootstrap`

Scaffold the methodology for a new project. Conversational — asks what you want to build, helps choose a tech stack, then creates:
- `CLAUDE.md` — Project guide for Claude instances
- `./do` — Task runner with placeholder commands
- `product/DDD/` — Starter glossary and context map
- `product/ADR/` — Empty, ready for decisions
- `product/plans/` — Empty, ready for plans

### `/plan`

Create a feature plan. Process:
1. Asks clarifying questions about the feature
2. Explores the codebase (CLAUDE.md, DDD docs, ADRs, source files)
3. Presents technical decisions to the user for approval
4. Identifies DDD and ADR implications
5. Writes a phased plan to `product/plans/todo/`
6. Reviews the plan with the user until approved

The plan document is the only output. No code changes, no DDD edits, no ADR creation.

### `/implement`

Execute a plan with sub-agent orchestration. The orchestrator:
1. Reads the plan and creates a task list — from the work item description, or from a plan file in the repo when the description points to one with a line `Plan: <path>` (read from `origin/main`)
2. For each phase: launches an implementation sub-agent, then a verification sub-agent
3. If verification fails with code errors: launches a fix sub-agent, re-verifies, repeats
4. If verification fails with infrastructure errors: stops and asks the user
5. Creates a focused commit per phase
6. Moves the completed plan to `product/plans/done/`

The orchestrator never implements, fixes, or verifies directly — it only delegates and commits. Sub-agents never skip tests and never change existing tests unflagged: such a change gets its own `existing-test:` commit and is listed at the top of the MR body for approval. The last phase of every plan is "Final Acceptance" (no skipped acceptance tests of the plan).

### `/revise <mr-url> <note-ids>`

One revision round of an open merge request, unattended (e.g. started by Stanze via `spr revise` when a reviewer comments). The scheduler passes the ids of the notes to address. The orchestrator works on the MR's own branch, turns the comments into items, delegates the changes to sub-agents, verifies with `./do check`, pushes one commit, redeploys the test environment (`./do test-deploy`) and answers every comment in its thread, plus one summary note when files changed. Before it answers or hands something over, it looks the fact up itself (CI variable set? pipeline green?). Notes are short and without tech speak (`/implement` § Notes for people, since 2.16.0). Every note it posts ends with `<!-- dev:revise -->`, so a scheduler can tell bot notes from reviewer notes even when both use the same token. Progress uses the same `wi-plan` / `wi-status` lines as `/implement`. It never merges, rebases, force-pushes or resolves threads.

### `/overseer` and `/plan-issue` — packages of work items (since 2.18.0)

Commands for working through several work items as one **package** (a GitLab milestone) with one approval instead of one planning conversation per work item:

- **`/overseer`** — interactive, local. Cuts the package with the owner: explores every work item in the code first, settles effect, acceptance, boundary and delivery per work item, presents all owner decisions of the package in one table, writes a `## Briefing` into each work item, and tests the briefings with a cold read (a sub-agent without the conversation lists what it would have to guess). Ends with the mandate — the one approval — and a milestone, then the handover to an unattended run where the project has one configured, otherwise the manual next steps. Since 2.23.0 parallel is the default: a work item waits for another only for a named reason (shared file or needed result). Uses existing work items; creates as few new ones as possible, one per feature. Reaches GitLab and GitHub only through the connector tools of the session (no `git` against a remote, no token), so it also runs from a phone.
- **`/plan-issue <work-item-url>`** — unattended. Reaches GitLab through the connector tools of the session (token and `curl` only on implementation machines). Writes the phased plan (same format as `/plan`) into the work item, below the marker line `<!-- dev:plan-issue:plan -->`. Decisions come from the briefing, the mandate and repo conventions; an owner decision that none of them covers is planned under a marked assumption and returned as a question (`Q1`: A assumed, B alternative). Tests are the planner's decision: new behaviour goes into the existing story whose flow it belongs to, a new story only for a new user flow; every change is recorded under "Story changes" and flagged by `/implement` in the MR. One review sub-agent, one correction round. Never waits, never changes the repo. Re-plans (`--answers`, `--replan`) replace the plan and keep phases that are already committed. Since 2.21.0: a sub-agent scans the other work items of the package and returns only what concerns this one; options that need a text carry a proposed one, so a bare letter settles a question; a re-plan replaces its earlier note; owner answers that approve a test change are listed under "Approvals given"; acceptance steps are planned only where the repo's rules allow them. Since 2.21.1 `/implement` lists test changes the plan decided under "Changed existing tests — planned, for information"; "needs approval" holds only unplanned ones.
- **`/overseer-run <milestone-url> <mandate-sha256>`** — trial since 2.22.0, never run so far. Takes one package from the approved mandate to "merged and checked live": planners in parallel, order, start labels, an independent review per merge request, revision requests, merge, live check, package report. Since 2.23.0 it starts every independent work item at once and re-checks each reason to wait before a turn ends. Meant for a scheduler that resumes one session per event (not built yet); can run in one local session that stays open. Reaches GitLab only through the connector tools.
- **`/overseer-run`** — in preparation, on the branch `draft/overseer-run`: the unattended session that takes a package from mandate to merged, resumed per event by a scheduler. Not part of this release.

`/plan` stays the interactive way to plan a single feature.

## Skills

### `/mend <mr-url>`

One mend round of an open merge request that no longer merges, unattended (since 2.17.0; e.g. started by Stanze via `spr mend` when GitLab could not rebase the MR by itself, or its pipeline is red). Rebases the MR branch onto its target, resolves conflicts through sub-agents that keep both sides' intent, verifies with `./do check` (and against the failed pipeline jobs), fixes what fails, pushes with `--force-with-lease`, redeploys the test environment and runs the live acceptance when code had to change. It always posts a note at the start and one result note at the end (what was resolved, what was fixed), with the `<!-- dev:revise -->` marker. It never merges, never uses plain `--force`.

### `live-acceptance`

The shared last loop of `/implement` and `/revise` (since 2.13.0):
- After the test deploy, a browser sub-agent logs in with the test users that `./do test-deploy` prints and uses the application itself, through the Playwright MCP tools — no scripts
- Every flow goes through to the effect (save, reload, the result where the user meets it) and cross-checks every role the change touches; "the new control is visible" never closes a flow (since 2.15.0)
- Flows also try what no criterion mentions (another value, one that cannot work, the action twice), and the browser sub-agent explores the changed screens; a server error is always a finding (since 2.16.0)
- Every checkpoint is proven with a screenshot, collected in a `## Live acceptance` evidence table
- A bug it finds is fixed, verified (`./do check`), pushed and redeployed, then all flows are checked again — at most 3 fix rounds
- `/implement`: passed → the MR is opened with the evidence table. Failed after 3 rounds → no MR; the table goes onto the work item, the author is mentioned, label `failed`. Starting the work item again resumes on the branch and runs only the live acceptance, with the author's new notes as hints (since 2.15.0)
- `/revise` checks all flows of the work item, not only what the reviewer commented on; on failure the summary note mentions the reviewers

### `verification-required`

Enforces `./do check` before any commit:
- `./do check` is mandatory, no exceptions
- Infrastructure failures = full stop, ask user for help
- Code failures = fix and re-verify until passing
- No partial verification (`./do lint` alone is not enough)

### `plan-before-code`

Suggests `/plan` before any implementation work:
- Always offers planning first, regardless of change size
- The user decides whether to plan — they can decline
- Planning includes DDD, ADR, and implementation phases

## The `./do` Script

Every project uses a `./do` script as its task runner:

| Command | Purpose |
|---------|---------|
| `./do build` | Build the project |
| `./do lint` | Run linter |
| `./do test` | Run tests |
| `./do run` | Run the project locally |
| `./do check` | Full verification — must pass before every commit |

`./do check` is the critical command. It defines whatever verification the project needs for full confidence. It is NOT simply "lint + build + test" — projects define their own pipeline (which may include deployment, integration tests, or other steps).

## Quick Start

1. Install the plugin via the marketplace
2. Run `/bootstrap` in a new project directory
3. Describe your first feature and run `/plan`
4. Fill in `./do` commands as your project develops
5. Run `/implement` to execute your plan

## Templates

The `templates/` directory contains reference formats for all generated files:

| Template | Used By |
|----------|---------|
| `CLAUDE.md.template` | `/bootstrap` |
| `glossary.md.template` | `/bootstrap` |
| `context-map.md.template` | `/bootstrap` |
| `context.md.template` | `/implement` (when creating bounded context docs from plan phases) |
| `adr.md.template` | `/implement` (when creating ADRs from plan phases) |
| `plan.md.template` | `/plan` (plan document format) |
| `do.template` | `/bootstrap` |
