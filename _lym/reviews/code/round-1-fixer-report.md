---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `827043b07`: the `SessionPlaces.Bolt` doc comment in `internal/areaengine/session.go` now lists the stencils and says a narrowed session can still rewrite the config, stencils, specs and board.
  The third bullet of `_lym/landing/summary.md` now says the overview and package doc already stated the grant and the field comment now names them too.
  `lym loom validate-description` answers ok.
  The description lies under `_lym`, so it is not in the commit.
- F2, commit `daa8efd78`: the `hubWideRoles` comment in `internal/areacli/session.go` now gives the prime's reason as its verbs creating, starting, landing and removing the hub's task worktrees and acting across them.
- Both comments are split at sentence boundaries, because `lym loom lint-comments` refused the wrapped lines of the first attempt.
  The lint and `go vet` on both packages pass.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
