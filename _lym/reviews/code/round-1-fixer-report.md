---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

F1 is `decision`-class and sits with the parent; this report leaves it out.

## Changes

- **F2** (`07a9157cc`): the doc comment of `TestBuildSettings_LeavesWorktreeSettingsOut` (`internal/shuttleengine/claudeengine/settings_test.go:44-47`) now limits the rule to a document built with no session scope.
  It also says a session scope may add its own `permissions.deny`.
  `permissions` stays in `worktreeKeys`.
  The first sentence is shorter than the review's wording so it fits the comment line limit.
  The assertion is unchanged, so no red-check was needed.
- **F3** (`e618d49b6`): the `settings.go` file header now calls the worktree-isolation hook the one Agent-tool *hook* deny.
  It also says every other Agent call runs beyond the agent types the session scope denies.
  The review's two lines are split into four sentences to pass `lint-comments`, which flagged the line length and a wrapped break.
- **F4** (`0aa6a194c`): changed as proposed in three places:
  - `doc.go:558` now says the Agent tool itself stays in every session.
  - `docs/overview.md:802` now says the Agent tool stays, though its listing drops the denied agent types.
  - The `sessionScopeFor` doc (`scope.go:145-146`) now names the memory, git status block and agent types a non-orch session still loses when the plugins read fails.
    It is split into two sentences to stay under the line limit.
- **Self-check twin of F3** (`081268862`): the package doc's matching sentence at `doc.go:510` now carries the same correction as the F3 header.

Every change is to comments only.
`lym gate test ./internal/shuttleengine/claudeengine` passed on tier0 (1203 passed, 0 failed) after F2–F4.
`go vet` and `lym loom lint-comments` passed after every commit, the last one included.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, `doc.go:510` still said every other Agent call runs, the claim F3 corrected in `settings.go`. Fixed as proposed in `081268862`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
