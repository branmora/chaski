---
name: chaski
description: Lightweight spec-driven development on GitHub's native issues. Use when brainstorming feature specs, breaking an approved spec into GitHub sub-issues with blocking edges, building an epic on an epic/<e> branch with per-task PRs, or running an independent adversarial review on an epic PR before merging to main.
---

# chaski: Spec-Driven Development on GitHub

Run each epic from a one-page spec. A person approves the specs up front; you build through GitHub's issue graph on an `epic/<e>` branch, and a fresh adversarial reviewer verifies the epic PR before it merges to the default branch.

## Starting Point (State-Aware)

When invoked, do two quick checks before acting:

1. **Discover project config** from `CLAUDE.md`, `AGENTS.md`, `package.json`, `pyproject.toml`, `Makefile`, or `.github/workflows/`:
   - Default branch (usually `main`)
   - Full test command (`<test command>`, for the epic `gate`)
   - Fast targeted test command (`<targeted test command>`, for per-task runs)
   - Acceptance test directory (default `tests/acceptance/`)
   - Reviewer (optional): fresh subagent by default, or a configured external CLI command for cross-model review
   Ask only if none of these can be inferred.
2. **Read current state** from `specs/` and open `epic` issues (`gh issue list --label epic --state open`), then resume at the right step below:
   - Planning new work / no approved specs yet → **1. Brainstorm**
   - Approved spec(s) (`Status: Approved`) without an epic issue → **2. Create epics**
   - Ready epic (open, unblocked, no sub-issues) → **3. Derive**
   - Open epic with ready sub-issues → **4. Build**
   - All sub-issues closed → **5. Adversarial review & gate**

## The Six Principles

1. **Spec First:** Describe outcomes, never the how. One page (`Why`, `What`, `Acceptance criteria`, `Non-goals`) in `specs/<number>-<name>.md`. *Test: Could two engineers build from this spec and both satisfy it?*
2. **Graph Over Files:** GitHub holds the plan and state (`epic` parent, `--parent` sub-issues, `--blocked-by` edges). Never duplicate status in files or edit specs to track progress. *Test: Can state be answered from issues alone?*
3. **Fence With Non-Goals:** Every non-goal stops a sub-issue from forming and bounds build and review. Deferred scope goes in future specs. *Test: Does each non-goal prevent a plausible mistake?*
4. **Derive, Then Work the Ready Set:** Derive sub-issues only when an epic is unblocked, so the breakdown sees the code its blockers left. Start only unblocked issues; keep task plans in session, not files. *Test: Did the model derive tasks from a person-approved spec?*
5. **Separate Building From Judging:** Whoever builds an epic never approves it. You are the **Builder**; a fresh subagent is the **Adversarial Reviewer**, seeing only the spec, epic PR diff, and repo (never your conversation or reasoning). *Test: Did the session that built the epic also approve merging it?*
6. **Close on Evidence:** Tasks close only immediately after their PR squash-merges into `epic/<e>`. Epics close only when `epic/<e> → main` (`Closes #<e>`) merges with a passing `gate` and a `Verdict: pass` on the latest head. *Test: Does every closed task link to a merged PR and every closed epic to an independent `Verdict: pass`?*

## The Loop

### 1. Brainstorm
Ask freely while drafting one-page specs in `specs/<number>-<name>.md`:

```markdown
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

The person marks ready specs `Status: Approved` (`Status: Draft` is never run) and commits them to `main`. From here, run autonomously without waiting on chat.

### 2. Create epics
Create one epic issue per approved spec with `--blocked-by` edges between epics:

```bash
gh issue create --title "Epic <number>: <name>" --label epic --body-file specs/<number>-<name>.md
```

### 3. Derive
When an epic `#<e>` is ready (open, unblocked, no sub-issues), materialize its atomic sub-issues in dependency order (respecting non-goals) and cut the epic branch:

```bash
gh issue create --title "<task>" --parent <e> --blocked-by <prev> --body "<task body>"
git switch -c epic/<e> origin/main && git push -u origin epic/<e>
```

### 4. Build (fast inner loop)
Query ready sub-issues (stop if GitHub truncates either list; never work while `main`'s `gate` is failing):

```bash
subs=$(gh issue view <e> --json subIssues -q 'if .subIssues.totalCount > (.subIssues.nodes | length) then error("sub-issue list is cut off") else .subIssues.nodes[].number end') || exit 1
for t in $subs; do
  ready=$(gh issue view "$t" --json state,labels,blockedBy -q 'if .blockedBy.totalCount > (.blockedBy.nodes | length) then error("blocker list is cut off") else .state == "OPEN" and all(.blockedBy.nodes[]; .state != "OPEN") and all(.labels[]; .name != "needs-human") end') || exit 1
  [ "$ready" = "true" ] && echo "ready -> #$t"
done
```

For each ready task `#<t>`, sequentially in your warm session:
1. `git switch -c task/<t> epic/<e>`
2. Implement `#<t>` and add acceptance tests for its criteria (avoid redundant mock-heavy tests). Record non-obvious choices in `DECISIONS/<number>-<name>.md` inside the PR.
3. Run `<targeted test command>` (fast checks for what changed, not the full suite).
4. Push, open a PR into `epic/<e>`, squash-merge it, and close `#<t>` with the PR URL (GitHub only auto-closes via `Closes` on the default branch):
   ```bash
   url=$(gh pr create --base epic/<e> --head task/<t> --title "<task>" --body "Part of #<e> · Task #<t>")
   gh pr merge task/<t> --squash --delete-branch && gh issue close <t> --comment "Merged into epic/<e>: $url"
   git switch epic/<e> && git pull --ff-only
   ```

### 5. Adversarial review & gate
When all sub-issues of `#<e>` are closed:
1. Sync `epic/<e>` with `origin/main`, push, and open the single epic PR:
   ```bash
   gh pr create --base main --head epic/<e> --title "Epic <number>: <name>" --body "Closes #<e>"
   ```
2. CI runs the full `gate` (`<test command>`) on PRs targeting `main`. (If the project has no CI, the reviewer runs `<test command>` locally on `epic/<e>`.)
3. Read `references/reviewer-prompt.md` and run the **Adversarial Reviewer** in a fresh context (no inherited conversation):
   - If the project configures an external reviewer CLI (for cross-model review, e.g. another model family via `gemini`, `codex`, or `claude`), run that command with the filled prompt.
   - Otherwise, spawn a fresh subagent in the current runtime.
   - **Strict boundary:** Pass ONLY the prompt from `references/reviewer-prompt.md`, the spec path, the epic PR number, the full test command (if no CI), and repo access. Never pass your implementation summary, assumptions, or reasoning.

### 6. Merge or fix
- **`Verdict: pass`** (on the latest head) **and passing `gate`**:
  ```bash
  gh pr checks epic/<e> && gh pr merge epic/<e> --squash --delete-branch
  ```
  `Closes #<e>` closes the epic automatically. Start a fresh session or compact before the next epic.
- **`Verdict: fail — <reasons>`**: Create sub-issue(s) under `#<e>` for each finding, fix them via `task/<t> → epic/<e>` PRs (which update the open epic PR), and spawn a fresh adversarial reviewer on the new head. Do not create sub-issues for non-blocking notes.

## When to Ask a Person

Decide open implementation questions yourself and note them on the issue or in `DECISIONS/`. Park an issue with `needs-human` (and keep working other ready issues) only when:

- The action cannot be undone or reaches outside the repo (deploy, publish, secrets, permissions, external systems)
- The work cannot be done without crossing a non-goal or changing what the approved spec means
- A task or review finding still fails after two attempts

Post one line in chat when an epic closes or an issue is parked. When nothing ready remains across approved epics, report what merged, which epics closed, what is parked and why, and the decisions taken.

## Guardrails

- **Everything through a PR:** never push to `main` directly.
- **No widening:** never add secrets, raise CI permissions, or edit branch protection.
- **Stay inside the repo:** never deploy, publish, or mutate external systems. Branches, PRs, labels, comments, merges on evidence, and closing epics are authorized.
