```yaml
lens: repo-invariants
outcome: reported
```

**Repo-invariants lens: per card, each invariant checked, held or broken**

- **Card 1**
  - Tier tags: held. The new `TestTrailerRules` and `TestCorrespondenceRules` are tier0 in `fabriccore`.
  - Reflective seams: held. No reflective seam test covers the core types.
  - Doc text: broken. The `trailer.go` file header goes stale.
  - Card order and D5: broken. `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` is deleted here, but its successor row arrives only in card 2.
  - Test callers: held. `snapshot_integration_test.go` (`commitWeftTaggedWithDate`) and `commit_integration_test.go:51` (`TestCommit_ResultFields`) are both listed.
- **Card 2**
  - Tier tag of `TestCommitFlow`: held.
  - Seam coverage of the new `Action.AllowEmpty` and the `Snapshot` commit part: held. No reflective test exists over `fabriccore.Action` or `Snapshot`, and the files that use reflect only call `DeepEqual`.
  - Doc text: broken. The `recordsgit.go` file header becomes false.
  - Card order: held. It uses card 1's core trailer functions after card 1.
- **Card 3**
  - Tier tag: held.
  - Doc text: held. The `anchormarker.go`, `anchorstop.go` and `moverecord.go` headers stay true, since the engine still refuses through the core.
  - Card order: held.
- **Card 4**
  - Tier tag: held.
  - New `Snapshot.AnchorChange` part: no reflective seam test covers it; held.
  - Doc text: held. The `anchorchange.go` header and `Apply` doc stay true.
  - Card order: held. It uses card 3's rules.
- **Card 5**: tier tag, doc text and card order held.
- **Card 6**: tier tag held. Doc text held. Card order held: it edits `TrailerCommits` after card 1 did.
- **Card 7**
  - Tier: held. The new `fabriccli` test is tier1.
  - Card order toward card 9: held. Every barred test import in the tree is in the five files card 7 changes: `transitionplant_helper_test.go`, `replay_integration_test.go`, `spawn_status_integration_test.go`, `landing_integration_test.go` and `onerepository_lifecycle_integration_test.go`. The test import histogram has exactly one `fabriccli`, `clihelp`, `boardengine`, `shedengine` and `shedrun` import, and two `boardkit` imports.
- **Card 8**: tier unchanged; doc text listed (`livestate_doc_test.go` and the test doc comments); held.
- **Card 9**
  - Tier and `//lym:guard` with no `//lym:watch`: held for a guard that scans `internal/` and `cmd/`, per `PATTERN-test-speed` lines 200–205.
  - Leaf rule: held. `TestLeafInvariant_NoIO` scans production files only.
  - Card order, guards passing after card 7: held for every kit and lower package fabric's tests import. An approximate production import closure of `tmuxkit`, `lymbin`, `locationkit`, `logcapture`, `fabrickit`, `permkit`, `pushledger`, `pauserecord`, `runproc`, `yamlengine`, `logger`, `proc`, `state`, `dotgit`, `configengine`, `weftname`, `gitkit`, `fslink`, `lock`, `gitrepo`, `gitexec`, `lymcwd` and `lymdirs` holds no `fabricengine` or cut module. `fabricengine`'s own production closure holds no cut module.
  - The tier0 budget sum, about 4.6 s across the cards, is within 60 s; held.
- **Card 10**
  - Doc text: broken. The fabric-core chain allowance text in `cmd/lym/testonlycode_linux_test.go` and the `PATTERN-test-only-code` close-out are on no card.
- **Card 11**: documentation only; no invariant applies.

**Findings**

1. **MEDIUM**, class `consistency`, `_lym/plan/01-trailer-and-correspondence-rules.md` (Delete `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted`). Card 1 deletes this test and names card 2's `TestCommitFlow` invalid-tag row as its holder. D5 lets a test go only in the same change that adds the test holding its assertion, so between commit 1 and commit 2 the rule "an invalid tag on an otherwise empty commit commits nothing on either side" is held by no test. Evidence: `internal/fabricengine/commit_integration_test.go:229-261`; decision record D5, "deleted only in the same change that adds the test that holds its assertion". Fix: move the deletion to card 2.

2. **LOW**, class `consistency`, `_lym/plan/02-commit-flow.md`. Card 2 moves the correspondence write out of `commitWeftLocked` into its own `ActionCorrespondenceWrite`. The `recordsgit.go` file header still says "A commitWeftLocked commit carries a Warp-SHA trailer and records the correspondence at once", and card 2 lists only member glyphs of that file, not the file. Evidence: `internal/fabricengine/recordsgit.go:3-4`. Fix: add `internal/fabricengine/recordsgit.go` header wording to card 2.

3. **LOW**, class `consistency`, `_lym/plan/01-trailer-and-correspondence-rules.md`. After card 1, `trailer.go` keeps only `TaskCommitOf`, but its header still says the file "holds fabric's helpers that format and parse that trailer in a commit message". No card lists the file. Evidence: `internal/fabricengine/trailer.go:1-4`, `124-128`.

4. **MEDIUM**, class `scope`, `_lym/plan/10-pattern-close-out.md`. The `testOnlyCodeAllowed` doc comment describes a live "temporary kind of entry" that "belongs to a fabric-core chain part", whose first production caller a named later part adds. This part is the chain's last, so that text goes stale here. The board entry's parent addition asks this close-out to state the allowance in `pattern/PATTERN-test-only-code.md`, or to check that no such entry is left and that the PATTERN text needs none. Card 10 lists neither `pattern/PATTERN-test-only-code.md` nor the comment. Evidence: `cmd/lym/testonlycode_linux_test.go:47-50`; `pattern/PATTERN-test-only-code.md` (no allowance text); board entry body, "## Added by the parent (2026-11-27)".

**Tool calls**

1. Grep for reflective and seam tests in the fabric packages, for pattern, docs and contracts naming the moved symbols, for `PATTERN-sole-parsers` lines, and for code reading `test-redundancy.md`. The manifest held none of these.
2. Read the `reflect` uses in two core tests and `commit_integration_test.go` lines 25–60 and 225–262. Needed to see which tests use `ParseWarpSHATrailerForTest` and the engine's `ErrInvalidSnapshotTag`.
3. An approximate production-import closure walk (grep of non-test imports) of every kit and lower package fabric's tests import, and of `fabricengine`. Needed to tell whether card 9's guards pass after card 7; the manifest held only direct imports.
