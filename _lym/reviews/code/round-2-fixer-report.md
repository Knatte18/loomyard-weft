---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the ruling's account in both files, but the change description says the test runs at a task key for a change touching a watched path, without the review's word \"only\", since an unreadable change or carry: false on the tier also runs it."
  - id: F9
    disposition: fixed
---

## Changes

- **F1** (commit e1ee51a87 for the pattern file): `pattern/PATTERN-test-speed.md` now says the `tier5` .NET test runs at a task key whose change touches a `gate.tiers.tier5.watch_paths` path, or under `--no-carry`, and that this is accepted because a farm change must be proved before it lands.
  `_lym/landing/summary.md` carries the same account under Design decisions, and `lym loom validate-description` passes on it.
  The test keeps no `//lym:only` marker.
  Fixed differently: the word "only" of the proposed description sentence is dropped.
- **F9** (commit 66392b8e0): added `gateslot.ReleaseGateKeyName()` and used it in the deploy's way forward, which now names `gate.gates.release`.
  `GatesKey` is `"gates"`, read at `internal/gateslot/keynames.go`.
- No test was added or changed.
- `lym gate test --guards` passed for F1, and `lym gate test --guards ./internal/gateslot ./tools/deploy` passed for F9.
  `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, "only" in the change description: fixed as proposed, by dropping the word.
- fix-proposal, LOW, the same "only": merged with the finding above.

## Disputed

## Deferred

## Handed to the parent

## Rulings

The arbiter's ruling on F1 reached this round through the review's `fix` key, not as a message to this session, so it has no entry here.
