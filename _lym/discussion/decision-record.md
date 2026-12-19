## Goal

```markdown
## Question

Which git commands make up the 5000 to 9500 git processes per tier that `lym gate report`'s `package_costs` shows
for `internal/loomcli`, `internal/battencli`, `internal/boardengine`, `internal/fabricengine`, `internal/fabriccli` and `internal/gatecli`,
and which of them can one process serve?

## Method

- Run each package's tier 1 tests once through `lym gate test` with git's own trace (`GIT_TRACE` to a file under the worktree's `.scratch/`)
  and tally the traces by subcommand and by calling lym function, in Go or with standard shell tools, never Python.
- Split the calls into production calls the tests exercise and calls the test setup makes.
- For each of the top calls, name a cheaper form:
  one `git for-each-ref` or `git cat-file --batch` in place of many `rev-parse` or `show` calls,
  a long-lived `cat-file --batch` process per repository, plumbing in place of porcelain, or a call that can be dropped.

## Output

A report under `docs/research/` with the tally, the proposed changes ranked by calls saved,
and for each a note on whether it changes lym's production behaviour.
Each proposal the operator takes becomes a task of its own.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - census-commit-first-changes-commitempty (class design, severity MEDIUM, open in rounds 1)
  - census-kept-answers-stale-under-other-writers (class design, severity MEDIUM, open in rounds 1)
  - census-top-calls-without-cheaper-form (class scope, severity MEDIUM, open in rounds 1)
  - clihelp-production-change-in-research-task (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-04eb28 -->
- Ruled by arbiter on 2026-12-19, on finding F4, at round 1 at Code-Bouncer of run git-call-census: Keep 528fa1c38 (clihelp Execute and ExecuteIn run nil args as an empty list) and its test from 1dd1c3000. The fix is correct, no production caller reaches it, and the report's Method depends on it.
<!-- /lym:ruling arbiter-r1-04eb28 -->
