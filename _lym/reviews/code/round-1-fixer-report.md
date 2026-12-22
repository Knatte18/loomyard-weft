---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed comments record that an older build set the marks, which is history that no docstring may hold. The InsideEnv and CodeStoreEnv comments instead say that lym sets the variable for no session and that a tent carries it only when its policy sets it."
  - id: F8
    disposition: fixed
---

## Changes

- F2: added `internal/shuttleengine/revival_test.go` with `TestRevival`.
  Red-checked twice in tier 0: with the filter run before the unwrap, and with the unwrap dropped.
  Both times the row `AWrappedLineIsUnwrappedBeforeTheFilterReadsIt` failed, and `revival.go` was restored afterwards.
- F3: `_lym/landing/summary.md` now holds `**Door:** one-way` and `**Blast radius:** sessions`.
- F4: ran the four tests, all passed, and named them with that result in `_lym/landing/summary.md`.
  The same passage names the new test file and the area it covers.
- F5: removed `ruleConfinement`, `confinesMost`, the confinement branch of `judgeKey` and the package doc's line about it.
- F6: replaced the orch exception's reason in `internal/creelengine` and dropped the clause in `pattern/PATTERN-agent-addressing.md`.
- F7 (fixed differently): rewrote the comments in `internal/tenting`.
- F8: closed the `Launch` literal of `codexengine` on its own line.

`lym loom validate-description` and `lym loom lint-comments` pass.
The `--guards` gate calls over the changed packages passed, and each reported that it ran no test of the packages the change reaches.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (history in the F7 docstrings): fixed with own change, in a second F7 commit.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
