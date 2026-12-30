# chaski: spec-driven development on GitHub

Run each epic from a short spec. A person approves the specs up front; the builder works through GitHub's issue graph on an epic branch, and a fresh adversarial reviewer verifies the epic before it lands on `main`.

## Project Config

- Default branch: `main`
- Test command (full epic gate): `<test command>`
- Targeted test command (per task): `<targeted test command>`
- Acceptance tests: `tests/acceptance/`
- Reviewer (optional): fresh subagent by default, or an external CLI command for cross-model review

## The Six Principles

### 1. Spec First

**Describe the outcome. Leave out the how.**

Keep each epic spec to a page (`Why`, `What`, `Acceptance criteria`, `Non-goals`) in `specs/<number>-<name>.md`. Criteria are observable outcomes, not implementation steps. Approving the spec (`Status: Approved`) is the person's main act.

| Instead of... | Write... |
| --- | --- |
| "Add login" | "A returning user logs in and stays logged in across visits" |
| "Make it secure" | "Passwords are stored hashed, never in plain text" |

**The test:** Could two engineers build from this spec and both satisfy it? If yes, it sits at the right altitude.

### 2. Graph Over Files

**GitHub holds the plan and the state. No second tracker.**

Epics are parent issues (`epic` label or `Epic` issue type). Tasks are sub-issues (`--parent`). Order is blocking edges (`--blocked-by`), between tasks or between epics. Progress is open and closed; specs are never edited to record progress.

**The test:** Can the current state of the work be answered from the issues alone?

### 3. Fence With Non-Goals

**Name what this epic will not do.**

Every line under Non-goals stops a sub-issue from forming and keeps both build and review inside scope. Deferred scope belongs in future specs, never as quiet additions to this one.

**The test:** Does each non-goal prevent a plausible mistake? A fence around nothing is noise.

### 4. Derive, Then Work the Ready Set

**A person approves the spec. The builder breaks it down. The graph says what is next.**

Derive an epic's sub-issues only when the epic is unblocked, so the breakdown sees the code its blockers left. Materialize tasks and blocking edges in one pass, start only unblocked issues, and keep per-task plans in the session rather than in files.

**The test:** Did the model derive the tasks from a person-approved spec?

### 5. Separate Building From Judging

**Whoever builds an epic never approves it.**

Two roles, defined by information boundaries rather than personas:

- **Builder** (main session): derives sub-issues, works ready tasks sequentially on `task/<t>` branches off `epic/<e>`, writes acceptance tests for each task's criteria, runs targeted tests, merges task PRs into `epic/<e>`, and opens the epic PR into `main`.
- **Adversarial Reviewer** (fresh session, once per epic PR): sees only the spec, the epic PR diff, and the repo; never the builder's conversation or reasoning. Audits tests against the spec's criteria, enforces non-goals, checks for cross-task bugs that show up in ordinary use, and posts a verdict on the epic PR.

**The test:** Did the session that built the epic also approve merging it to `main`?

### 6. Close on Evidence

**Issues close on merged code and independent verification. Never by hand.**

Each task closes only immediately after its PR squash-merges into `epic/<e>`. Each epic closes only when its `epic/<e> → main` PR (`Closes #<e>`) merges with a passing full `gate` and a `Verdict: pass` from a fresh adversarial reviewer on the PR's latest head.

**The test:** Does every closed task point to a merged PR, and every closed epic to a passing `gate` and an independent `Verdict: pass`?

## The Loop

1. **Brainstorm:** Ask freely while writing specs (`specs/<number>-<name>.md`). The person marks ready specs `Status: Approved` (`Status: Draft` is never run) and commits them to `main`.
2. **Create epics:** Create an epic issue per approved spec, with `--blocked-by` edges between epics.
3. **Derive:** When an epic is ready (open, unblocked, no sub-issues), create `epic/<e>` from `origin/main` and materialize its atomic sub-issues with `--parent` and `--blocked-by`, respecting non-goals.
4. **Build:** Loop over ready sub-issues in the main session:
   - Branch `task/<t>` from `epic/<e>`.
   - Implement `#<t>` and add acceptance tests for its criteria (avoid redundant mock-heavy tests).
   - Run `<targeted test command>` (fast checks for what you changed, not the full suite).
   - Open a PR `task/<t> → epic/<e>`, squash-merge it, and close `#<t>` with the PR link.
   - Record non-obvious choices in `DECISIONS/<number>-<name>.md` inside the relevant task PR.
5. **Adversarial review & gate:** When all sub-issues of `#<e>` are closed, sync `epic/<e>` with `origin/main`, push, and open one PR: `epic/<e> → main` (`Closes #<e>`).
   - CI runs the full `gate` (`<test command>`) on PRs targeting `main`. (If the project has no CI, the reviewer runs `<test command>` locally on `epic/<e>`.)
   - Run a fresh **Adversarial Reviewer** (spawn a fresh subagent, or invoke the configured external reviewer CLI for cross-model review) with only the spec, the epic PR diff, and repo access. It must:
     - Verify every acceptance criterion has a real, non-trivial test (not mocked away or hardcoded).
     - Check every non-goal, cross-task seams, and regressions. Fail only for a missing or weak criterion test, a violated non-goal, a failing `gate`, or a bug that breaks a criterion in ordinary use or causes data loss or a security problem. Anything else is a non-blocking note.
     - On a re-review, check the earlier findings and the changes since the last reviewed commit, not the whole epic again.
     - Post `Verdict: pass` or `Verdict: fail — <reasons>` on the epic PR.
6. **Merge or fix:** On `Verdict: pass` (on the latest head) and passing `gate`, merge `epic/<e> → main`; `Closes #<e>` closes the epic. Start a fresh session or compact before the next epic. On `Verdict: fail`, create sub-issues under `#<e>` for each finding, fix them via `task/<t> → epic/<e>` PRs, and run a fresh reviewer again. Do not create sub-issues for non-blocking notes.

## Names

| Name | Meaning |
| --- | --- |
| `epic` | Label on an epic's parent issue (or `Epic` issue type in an org) |
| `Status: Approved` | Spec line authorizing autonomous work (`Status: Draft` holds it back) |
| `epic/<e>` | Integration branch for epic `#<e>`; merges to `main` via one PR |
| `task/<t>` | Branch for sub-issue `#<t>`; merges to `epic/<e>` via PR |
| `needs-human` | Issue parked for a person on a critical decision; leaves the ready set |
| `gate` | Full test suite check on `epic/<e> → main` PRs (and `main`) |
| `Verdict: pass` / `Verdict: fail — <reason>` | First line of the adversarial reviewer's comment on the epic PR |

## Spec Template

```
# <Epic> — Spec
Status: Draft

## Why
The problem, in two to four sentences.

## What
What it does. The outcome, not the method.

## Acceptance criteria
- Testable, observable outcomes.

## Non-goals
The fence. Each line stops a sub-issue from forming.
```

## Commands

Materialize an epic and its tasks in dependency order, then create the epic branch:

```bash
gh issue create --title "Epic <number>: <name>" --label epic --body-file specs/<number>-<name>.md
gh issue create --title "<task>" --parent <e> --blocked-by <prev> --body "<task body>"
git switch -c epic/<e> origin/main && git push -u origin epic/<e>
```

Find ready tasks (stop if GitHub truncates either list; never work while `main`'s `gate` is failing):

```bash
subs=$(gh issue view <e> --json subIssues -q 'if .subIssues.totalCount > (.subIssues.nodes | length) then error("sub-issue list is cut off") else .subIssues.nodes[].number end') || exit 1
for t in $subs; do
  ready=$(gh issue view "$t" --json state,labels,blockedBy -q 'if .blockedBy.totalCount > (.blockedBy.nodes | length) then error("blocker list is cut off") else .state == "OPEN" and all(.blockedBy.nodes[]; .state != "OPEN") and all(.labels[]; .name != "needs-human") end') || exit 1
  [ "$ready" = "true" ] && echo "ready -> #$t"
done
```

Merge a task into `epic/<e>` after `<targeted test command>` passes (GitHub only auto-closes via `Closes` on the default branch, so close `#<t>` on merge):

```bash
url=$(gh pr create --base epic/<e> --head task/<t> --title "<task>" --body "Part of #<e> · Task #<t>")
gh pr merge task/<t> --squash --delete-branch && gh issue close <t> --comment "Merged into epic/<e>: $url"
```

Open and merge the epic PR once all sub-issues are closed, `gate` passes, and the adversarial reviewer posts `Verdict: pass` on the latest head:

```bash
gh pr create --base main --head epic/<e> --title "Epic <number>: <name>" --body "Closes #<e>"
gh pr checks epic/<e> && gh pr merge epic/<e> --squash --delete-branch
```

## When to Ask a Person

After specs are approved, work autonomously without waiting on chat. Decide open implementation questions yourself and note them on the issue (or in `DECISIONS/`).

Park an issue with `needs-human` (and continue with other ready work) only when:

- The action cannot be undone or reaches outside the repo (deploy, publish, secrets, permissions, external systems)
- The work cannot be done without crossing a non-goal or changing what the approved spec means
- A task or review finding still fails after two attempts

Post one line in chat when an epic closes or an issue is parked. When nothing ready remains across approved epics, report what merged, which epics closed, what is parked and why, and the decisions taken.

## Guardrails

- **Everything through a PR:** never push to `main` directly.
- **No widening:** never add secrets, raise CI permissions, or edit branch protection.
- **Stay inside the repo:** never deploy, publish, or mutate external systems. Branches, PRs, labels, comments, merges on evidence, and closing epics are authorized.
