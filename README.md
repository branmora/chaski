<div align="center">
  <img src="assets/logo.svg" alt="" width="96" height="96" />
  <h1>chaski</h1>
  <p><strong>Ship fast with coding agents, on GitHub's own issues.</strong></p>
  <p>A lightweight convention for solo developers and small teams.<br/>One skill to install (or one file to copy) · One approval · Free-tier GitHub · No tracker, nothing new to install</p>
</div>

A lightweight convention for spec-driven development on GitHub's native issue features. Work runs in two phases. In **brainstorming**, a person and the agent write one short spec per epic and the person approves the set. In the **autonomous run**, the main session builds through GitHub's issue graph on an epic branch, and a fresh adversarial reviewer verifies the whole epic before it merges to `main`.

<p align="center">
  <img src="assets/loop.svg" alt="chaski two-phase workflow: spec approval, builder inner loop on epic branches, and epic-level adversarial review before merging to main" width="100%" />
</p>

## The Problem

Spec-driven development tools keep growing a project-management layer of their own. Specs, task lists, status, and dependencies all land in files: a `specs/` tree, a state JSON, steering documents. That layer made sense when GitHub issues were flat and could not express hierarchy or dependencies.

Four problems follow:

- **A second source of truth.** Status lives in files and also in the issue tracker, and the two drift.
- **No home for dependencies.** "This epic needs that one first" has nowhere native to live, so order survives in someone's memory.
- **State that dies on reset.** A plan held in chat or scratch files vanishes on context reset, and the agent rebuilds it differently.
- **Agents grading their own work, or drowning in ceremony.** Either the session that wrote the code declares it done with weak tests, or a heavy multi-agent harness adds per-task reviews and full test runs that turn a 20-minute epic into an hour of waiting.

## The Solution

GitHub issues now express hierarchy and dependencies directly, all scriptable through `gh`: sub-issues, blocking relationships, and issue types. Branches, pull requests, and CI checks already exist too. Keep the fast inner loop in one warm session on an `epic/<e>` branch, and run the heavy verification (the full test `gate` and a fresh **Adversarial Reviewer**) once at the `epic/<e> → main` PR. Six principles put it to work.

| Principle | Addresses |
| --- | --- |
| **Spec First** | Scattered intent, specs that drift from the code |
| **Graph Over Files** | A second source of truth, state lost on reset |
| **Fence With Non-Goals** | Scope creep, bloated epics |
| **Derive, Then Work the Ready Set** | Hand-written task lists, unclear order |
| **Separate Building From Judging** | Agents grading their own work, without per-task drag |
| **Close on Evidence** | A graph that reports claims instead of facts |

## What It Looks Like

Take a feature: user accounts. Start with a one-page spec, `specs/001-user-authentication.md`:

```
# User Authentication — Spec
Status: Approved

## Why
Today everything is anonymous and lost on refresh. Users need accounts to save work.

## What
Email-and-password signup, login, logout, and a session that persists across visits.

## Acceptance criteria
- A visitor creates an account with email and password
- A returning user logs in and stays logged in across visits
- A logged-in user can log out
- Passwords are stored hashed, never in plain text

## Non-goals
- No social login in v1
- No password reset flow yet
- No two-factor auth
```

It comes out of a brainstorm, usually alongside the other specs of the project. Once the questions run out, the person marks each ready spec `Status: Approved` and commits them. That is the last answer the agent waits for. It breaks the spec into atomic sub-issues, respecting the non-goals, and materializes them to GitHub in one pass:

```bash
gh issue create --title "Epic 001: User authentication" --label epic --body-file specs/001-user-authentication.md              # -> #1
gh issue create --title "User schema and password hashing" --parent 1                --body "Passwords are stored hashed"      # -> #2
gh issue create --title "Signup endpoint and form"         --parent 1 --blocked-by 2 --body "A visitor creates an account"     # -> #3
gh issue create --title "Login and session persistence"    --parent 1 --blocked-by 2 --body "A returning user stays logged in" # -> #4
gh issue create --title "Logout"                           --parent 1 --blocked-by 4 --body "A logged-in user can log out"     # -> #5
```

GitHub now holds the whole plan:

```
#1  Epic 001: User authentication          [epic]
├─ #2  User schema and password hashing    ready
├─ #3  Signup endpoint and form            blocked by #2
├─ #4  Login and session persistence       blocked by #2
└─ #5  Logout                              blocked by #4
```

The builder creates `epic/1` from `main` and works through the ready tasks sequentially in one warm session:

1. Branch `task/2` from `epic/1`, implement `#2` with acceptance tests, run fast targeted tests, open a PR into `epic/1`, squash-merge it, and close `#2` linking the PR.
2. `#3` and `#4` unlock; build and merge each into `epic/1`, then `#5`. None of these task PRs trigger the slow full test suite or wait on a cold reviewer.
3. Once all sub-issues are closed, open one PR: `epic/1 → main` (`Closes #1`). CI runs the full `gate` once while a fresh **Adversarial Reviewer**, blind to the builder's session, audits the epic diff and its tests against the spec.
4. If the reviewer finds a gap or a weak test (`Verdict: fail`), findings become new sub-issues fixed via task PRs into `epic/1`, followed by a fresh review of those fixes. On `Verdict: pass` and a green `gate`, `epic/1` merges to `main` and `#1` closes automatically.

`main` never sees unreviewed or half-built code, and every epic pays the full gate and review cost only once.

## The Six Principles in Detail

### 1. Spec First

**Describe the outcome. Leave out the how.**

A spec records why an epic exists and what done looks like, and stays out of the method. A spec that records the outcome survives many implementations; one stuffed with steps rots on the first change of plan.

- Keep it to a page: `Why`, `What`, `Acceptance criteria`, `Non-goals`
- Write criteria as observable outcomes
- Leave the method to the builder
- Commit it to the repo so it travels with the code

**The test:** Could two engineers build from this spec and both satisfy it? If yes, it sits at the right altitude.

### 2. Graph Over Files

**GitHub's issue graph is the plan and the state.**

The breakdown lives as sub-issues under the epic. The order lives as blocking edges. Progress lives in open and closed. Nothing duplicates it in a file, so nothing drifts, and a context reset loses no plan because the plan was never in the context.

- **Epic:** a parent issue, marked with an `epic` label or an `Epic` issue type
- **Tasks:** sub-issues of the epic
- **Order:** blocking edges, between tasks and between epics alike
- **Progress:** read straight from the issues; the spec is never edited to record it

**The test:** Can the state of the work be answered from the issues alone?

### 3. Fence With Non-Goals

**The non-goals section does real work.**

Every line under Non-goals stops a sub-issue from forming and keeps the builder inside scope. In the example, "no password reset yet" is why a reset task never appeared. The adversarial reviewer reads the same fence, so it holds through review as well as derivation.

- Name what the epic will not do, and where that work lives instead
- Treat deferred scope as future epics, never as quiet additions to this one
- Recheck the fence while deriving sub-issues

**The test:** Does each non-goal prevent a plausible mistake? A fence around nothing is noise.

### 4. Derive, Then Work the Ready Set

**A person approves the spec. The builder decomposes it. Work flows in unblocked order.**

Hand-writing every substep wastes effort and over-specifies the how. The person's judgment goes into the spec, where it is cheapest. The builder derives atomic sub-issues only when an epic is unblocked, so the breakdown sees the code its blockers left. Per-task plans stay in the session and are never written down.

- Derive an epic when it becomes ready
- Materialize sub-issues and blocking edges in one pass
- Start only issues with no open blockers
- Record non-obvious choices in `DECISIONS/<number>-<name>.md` inside the relevant task PR

**The test:** Did the model derive the tasks from a spec a person approved?

### 5. Separate Building From Judging

**Whoever builds an epic never approves it.**

Per-task orchestration and per-task reviews add cold-start latency and mostly inspect tiny slices in isolation. Real bugs live across tasks and in weak tests. Two roles keep speed high and judgment independent:

- **Builder** (main session): derives sub-issues, works ready tasks on `task/<t>` branches off `epic/<e>`, writes acceptance tests, runs fast targeted tests, and merges task PRs into `epic/<e>`.
- **Adversarial Reviewer** (fresh session, once per epic PR): sees only the spec, the `epic/<e> → main` diff, and the repo, never the builder's conversation or reasoning. Audits tests against every criterion (catching mocked-out or tautological tests), enforces non-goals, and checks for cross-task bugs that show up in ordinary use. Re-reviews cover the earlier findings and the changes since the last reviewed commit; unusual cases are non-blocking notes.

For stronger independence, you can run the adversarial reviewer on a different model family than the builder (for example, Claude builds and Gemini or Codex reviews). Because the reviewer only needs repo access and `gh`, you can configure an optional external CLI command or run `skills/chaski/references/reviewer-prompt.md` from a second tool on the open epic PR.

**The test:** Did the session that built the epic also approve merging it to `main`?

### 6. Close on Evidence

**Issues close on merged code and independent verification. Never by hand.**

Each task PR merges into `epic/<e>` after targeted tests pass, and the task closes immediately referencing that merged PR. The epic itself closes only when its `epic/<e> → main` PR (`Closes #<e>`) merges after both the full `gate` passes and a fresh adversarial reviewer posts `Verdict: pass` on the latest head.

**The test:** Does every closed task point to a merged PR, and every closed epic to a passing `gate` and an independent `Verdict: pass`?

## Why Lite

A lighter convention earns its place three ways:

- **No second tracker.** No state files to sync, no drift, and full recovery after any context reset because GitHub holds the graph.
- **Fast inner loop.** One warm builder session cruises through an epic's tasks with targeted tests, with no orchestrator overhead, no per-task cold starts, and no 5-minute full-suite waits between tasks.
- **High-leverage review.** Spending one fresh adversarial review on the whole `epic/<e> → main` PR catches cross-task bugs and weak tests better than five tiny task reviews, at a fraction of the time and token cost.

Heavier frameworks add phases, orchestrators, and custom harnesses that pay off at large scale. For a solo developer or a small team, a one-page spec, GitHub's issue graph, and an epic-level adversarial review cover the same ground with far less to carry.

## Install

First, make sure your GitHub CLI is **2.94.0 or later** (the release that added `--parent` and `--blocked-by`):

```bash
gh --version  # upgrade with: brew upgrade gh  /  winget upgrade GitHub.cli
```

### As a Skill (Claude Code, Codex, Cursor, and other Agent Skills tools)

Install once and invoke `/chaski` in any GitHub repository, with zero always-on context cost when you aren't running an epic:

```bash
npx skills add branmora/chaski
```

Or install manually by copying [`skills/chaski/`](skills/chaski/) into `~/.claude/skills/chaski/` (global) or `.claude/skills/chaski/` (per-project). The skill auto-discovers your project's test commands and spawns the fresh adversarial reviewer using [`skills/chaski/references/reviewer-prompt.md`](skills/chaski/references/reviewer-prompt.md).

### As a single `AGENTS.md` file

If you prefer a per-repo instructions file without skills:

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/branmora/chaski/main/AGENTS.md
```

Fill in the `Project Config` lines at the top of `AGENTS.md` (default branch, full test command, targeted test command). If the project already has an `AGENTS.md`, append the convention instead of replacing it.

[Claude Code 2.1.277 and later](https://code.claude.com/docs/en/changelog) reads `AGENTS.md` by default when the project has no `CLAUDE.md` or `CLAUDE.local.md`. If the project has either file, or a Claude Code session [cannot load `AGENTS.md` directly](https://code.claude.com/docs/en/memory#when-agentsmd-support-is-unavailable), add this import to `CLAUDE.md`:

```
@AGENTS.md
```

## Requirements

- **GitHub Free** is enough: sub-issues, blocking relationships, PRs, and 2,000 free private Actions minutes/month (unlimited on public repos) are all included.
- **`gh` 2.94.0 or later**, the release that added `--parent` and `--blocked-by`.
- **A CI `gate` workflow** (optional) that runs the full test suite only when an epic PR targets `main` (and on pushes to `main`), so task PRs into `epic/<e>` never burn CI minutes or stall the builder:

```yaml
# .github/workflows/gate.yml
name: gate
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm test
```

If a project has no CI, the adversarial reviewer runs `<test command>` locally on `epic/<e>` instead. Issue types need a GitHub organization (available on Free orgs); personal repos use the `epic` label and everything else works the same.

## The Name

The chaskis were the relay runners of the Inca road network: a message crossed the Andes passed from runner to runner, each carrying it across their own stretch. Here the work passes cleanly from spec to builder to adversarial reviewer, and the record travels with it in GitHub's issue graph.
