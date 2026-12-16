---
dispositions:
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
---

# Round 3 fixer-report

## Changes

Both premises hold against the code.
`internal/testkit/farmkit/farmkit.go:79` and the `farmlisten` tests pass `langtable.Shipped()`,
and `TestKindRegistries_CoverEveryDeclaredKind` (`internal/farmserve/language_test.go:68`) reads `langtable.ToolchainKinds()` and `langtable.DependencyKinds()`.
`Approve` (`internal/peerengine/record.go:159-165`) overwrites `PublicKey`, and `pinHubs` (`record.go:281-291`) keeps each unchanged origin's port.

- **F26 (fixed).** The fix takes the stand-in option for language facts and the keep-in-lym option for releases.
  - D3: the farm layer declares and exports its kind lists, and a module `tier0` test holds every registry to them.
    The stand-ins are now a list of three: the job stand-in in the starter package,
    the hub facts stand-in in the plain test-support package,
    and named language fact sets in the plain package, each held by a lym contract test.
    The tests that install or push a release, D16's among them, stay in lym with `lymbin`.
    The rationale now names three stand-ins and `langtable`.
  - D4: the starter package also starts the job stand-in's job commands.
  - D5: `farmkit`'s listener options take the shipped language fact set, and the release tests D3 keeps stay in lym with `lymbin`.
  - Criteria: a new `tier0` D3 criterion covers the language fact sets, the shipped set's language list, the kind lists against `langtable` and the module's registry test.
    The farm run criterion now says "stand-ins".
    The D16 criterion now runs in lym with `lymbin`.
  - `PATTERN-test-stand-ins` now reads "save `lymnet`'s contract-tested stand-ins for lym".
- **F27 (fixed).** D8 now treats an approval that changes an approved peer's public key as a revoke of the old key:
  all the peer's earlier ports are parked, and every hub gets a new port, the unchanged origins included.
  D8's Bound states this, and its rationale cites `Approve` and `pinHubs`.
  The D8/D9 `tier1` criterion gains the row for a peer approved again with a new key.
- Support log: a Round 3 entry under Review rounds.

No test was added or changed: the target is a decision record, so no red-check applies.

## Self-check

- fix-claims, MEDIUM, "the installed `lym`" was wrong because the probe runs the release's binary before installing it: fixed. D3 now reads "the release's own `lym` … before it is installed".
- fix-proposal, MEDIUM, the shipped language set could fall behind `langtable` without failing a test: fixed. The D3 bullet and criterion now require the shipped set to name exactly `langtable.Shipped().FarmLanguages()`.
- fix-proposal, LOW, nothing held each module registry to the exported kind lists: fixed. D3 and its criterion now add a module `tier0` test that fails when a registry lacks a kind.
- fix-consistency: no findings.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
