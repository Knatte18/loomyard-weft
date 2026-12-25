---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed sentence says hubgeom builds from the strings this package returns too, but hub wiring builds its Geometry from a Location, so the doc names standalonegeom and a standalone run alone."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed three exceptions leave out the two source guards, remoterefslock_test.go and builderbudget_test.go, so the list names them too."
  - id: F5
    disposition: fixed-differently
    reason: "Cleanup also branches on the layout, through PlainArchiveTagsOnOrigin, so the text lists the branches without a count and includes that one."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed list still left out kit failures: testmain's Main on a leftover socket or process, lymbin and farmstart on a farm process that does not exit, and farmkit's other bounded waits."
  - id: F7
    disposition: fixed-differently
    reason: "hubgeom's namedAccountLetters reads beam.account the same way, so the text names both account letter reads."
---

# Changes

Only documentation changed: the package comment of `internal/cliwire/doc.go` and five files under `pattern/`.
No test was added or changed, so there was nothing to red-check.
`lym gate test --guards` passed after the last edit, and `lym loom lint-comments` reported no finding.

- F1: `internal/cliwire/doc.go` drops the claim that two packages are the only `Geometry` constructors.
- F2 (in `PATTERN-cwd-resolution`): the three engines no longer "resolve no cwd", and the `fabricengine` bullet names its two `lymcwd.Resolve` calls.
- F3 (same file): `EndSessionByName` is in the list of production builders.
- F4: `PATTERN-fabric-core` lists the exceptions to broad flow tests, fixed differently.
- F5: `PATTERN-single-repo-hub` lists the one-repository branches, fixed differently.
- F6: `PATTERN-test-isolation` adds the missing kit failures, fixed differently.
- F7: `PATTERN-config-layers` names the account letter reads, fixed differently.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, cleanup's plain-tag listing missing from the F5 count: fixed as proposed.
- fix-proposal, MEDIUM, `hubgeom` builds nothing from the told strings (F1): fixed as proposed.
- fix-code-consistency, MEDIUM, the same F5 gap: merged with the fix-proposal finding, fixed.
- fix-code-consistency, LOW, `namedAccountLetters` outside every named read (F7): fixed as proposed.
- fix-code-consistency, LOW, `builderbudget_test.go` missing from the F4 list: fixed as proposed.
- fix-code-consistency, unchecked F6 set: I read `testmain.Main`'s end-of-run check, which does fail a run, and added it.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
