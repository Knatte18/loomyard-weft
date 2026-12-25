---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed membership rule is incomplete: hibernateconfig degrades although internal/hibernatecli/doc.go calls the module hub-only, because a hub with no base file must still load. The bullet names that second ground too."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1, `docs/overview.md`, Cwd Resolution Invariant: the four edits the finding names.
- F2, `pattern/PATTERN-config-layers.md`, Strictness (fixed differently): a bullet that points at `cmd/lym/configstrictness_test.go` and states when a module degrades and when it is strict.
- F3, `docs/design/gui/spec.md`, Board: three bullets on the built differences.
- F4, `pattern/PATTERN-test-speed.md`: the sentence on non-tier holders no longer says the `gateslot` doc lists them.
- F5, `docs/overview.md`, `internal/gopanic/` line: a panic halts the run and does not crash the dobby.
- F6, `docs/typescript-hub.md`: "The two settings".
- F7, `docs/shared-libs/configengine.md`: dropped the colon.

No test was added or changed.
`lym gate test --guards` passed over the first edits together before their per-group commits, and again after the F2 rewording.

The comments on `configStrictnessDegradingSet` and `configStrictnessStrictSet` in `cmd/lym/configstrictness_test.go` still state the narrower membership rule.
They were left as they are, since no finding points at that file.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, the F2 bullet states a rule that hub-only degrading modules break: fixed as proposed by the lens (second ground added).

## Disputed

## Deferred

## Handed to the parent

## Rulings
