# Example: one epic, end to end

This is the full version of the user-authentication epic from the README, with the task bodies, branch flow, working queries, and epic-level adversarial review.

## 1. The spec

`specs/001-user-authentication.md`:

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

## 2. Derive

Once the spec reads `Status: Approved`, the builder breaks it into atomic sub-issues, respecting the non-goals, without asking again.

Four tasks come out. Schema and hashing come first because signup and login depend on it; logout depends on a session existing, so it follows login. Notice what the fence kept out: no reset task, no social-login task.

## 3. Materialize & start the epic branch

Create the epic, then the tasks in dependency order so every reference already exists, and cut `epic/1` from `origin/main`. No organization here, so the epic uses a label. Each task body stays small and avoids the how (shown in full for `#4`):

```bash
gh issue create --title "Epic 001: User authentication" --label epic --body-file specs/001-user-authentication.md              # -> #1
gh issue create --title "User schema and password hashing" --parent 1                --body "Passwords are stored hashed"      # -> #2
gh issue create --title "Signup endpoint and form"         --parent 1 --blocked-by 2 --body "A visitor creates an account"     # -> #3
gh issue create --title "Login and session persistence"    --parent 1 --blocked-by 2 --body-file - <<'EOF'                     # -> #4
## Description
Authenticate a returning user and keep them logged in across visits.

## Acceptance criteria
- Valid email and password returns an authenticated session
- The session persists across browser restarts
- Invalid credentials are rejected without revealing which field was wrong

## Non-goals
- Does not handle signup (that is #3)
- Does not handle logout (that is #5)
EOF
gh issue create --title "Logout"                           --parent 1 --blocked-by 4 --body "A logged-in user can log out"     # -> #5

git switch -c epic/1 origin/main && git push -u origin epic/1
```

## 4. The resulting graph

```
#1  Epic 001: User authentication          [epic]
├─ #2  User schema and password hashing    ready
├─ #3  Signup endpoint and form            blocked by #2
├─ #4  Login and session persistence       blocked by #2
└─ #5  Logout                              blocked by #4
```

## 5. Find ready work

Read the lists of sub-issues and blockers, not the summary counters, and stop if either is cut off:

```bash
subs=$(gh issue view 1 --json subIssues -q 'if .subIssues.totalCount > (.subIssues.nodes | length) then error("sub-issue list is cut off") else .subIssues.nodes[].number end') || exit 1
for t in $subs; do
  ready=$(gh issue view "$t" --json state,labels,blockedBy -q 'if .blockedBy.totalCount > (.blockedBy.nodes | length) then error("blocker list is cut off") else .state == "OPEN" and all(.blockedBy.nodes[]; .state != "OPEN") and all(.labels[]; .name != "needs-human") end') || exit 1
  [ "$ready" = "true" ] && echo "ready -> #$t"
done
```

Early on this prints `#2` alone. Merge it and run again: `#3` and `#4` are ready. Merge `#4`: `#5` is ready. The queue is derived from the graph, never maintained by hand.

## 6. Work the tasks (fast inner loop)

The builder stays in one warm session and works through the ready tasks sequentially against `epic/1`. For `#4`:

```bash
git switch -c task/4 epic/1
# implement login & session persistence + tests/acceptance/test_login.py
# run targeted tests only (e.g. pytest tests/acceptance/test_login.py)
git push -u origin task/4
url=$(gh pr create --base epic/1 --head task/4 --title "Login and session persistence" --body "Part of #1 · Task #4")
gh pr merge task/4 --squash --delete-branch && gh issue close 4 --comment "Merged into epic/1: $url"
git switch epic/1 && git pull --ff-only
```

Because the PR targets `epic/1` (not `main`), it does not trigger the slow full CI `gate` or wait on a reviewer. If `#4` involves a non-obvious choice (such as a 30-day session lifetime), the builder records it in `DECISIONS/001-session-lifetime.md` inside the PR and keeps moving.

## 7. Epic PR & Adversarial Review

Once `#2`, `#3`, `#4`, and `#5` are all closed, the builder syncs `epic/1` with `origin/main` and opens the single epic PR:

```bash
gh pr create --base main --head epic/1 --title "Epic 001: User authentication" --body "Closes #1"
```

Two things happen at once:
- GitHub Actions runs the full `gate` (`<test command>`) on the epic PR.
- A fresh **Adversarial Reviewer** (blind to the builder's session) inspects `specs/001-user-authentication.md`, `gh pr diff`, and the repo. It checks every criterion, audits the tests, enforces non-goals, and checks for cross-task bugs that show up in ordinary use:

```
Verdict: fail — 2 findings

1. Cross-task seam (#3 vs #4): signup stores emails as-is while login lowercases them, so mixed-case signups cannot log in.
2. Weak test (#4): `test_session_persists` only checks that a cookie header is returned; it does not assert an `Expires` or `Max-Age` attribute, so a browser restart would drop the session.
```

The builder turns those findings into a sub-issue `#6` under `#1`, fixes both on `task/6 → epic/1` (which automatically updates the open epic PR), closes `#6` on merge, and runs a fresh adversarial reviewer on the new head, which checks those findings and the changes since the last review:

```
Verdict: pass

All four spec criteria have real acceptance tests, email normalization is consistent across signup and login, session cookies set Max-Age, and all non-goals hold.
```

With `gate` green and `Verdict: pass` on the latest head, the builder merges the epic PR:

```bash
gh pr checks epic/1 && gh pr merge epic/1 --squash --delete-branch
```

`Closes #1` closes the epic automatically on `main`. Before starting the next approved epic, start a fresh session or compact context.

## Cross-epic dependencies

Epics block other epics the same way tasks do. If a "User profile" epic cannot start until authentication ships:

```bash
gh issue edit <profile-epic#> --add-blocked-by 1
```

Containment and dependency are separate graphs. Parent and child say what is part of what; blocking edges say what waits on what, at any level.
