```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. Check each card for reflective test seams, tier tags on new test files, doc and PATTERN text a card falsifies, and whether each card can pass its own gate given the cards before it.

**Per card, each invariant checked**

- **Card 1**
  - Test seams: held. No reflective test covers `planReconcile`'s parameters.
  - Tier tags: held. It adds rows to the existing tier0 tests.
  - Docs: held. `internal/reedengine/doc.go` is edited.
  - Card order: held. The only callers of the changed signatures are `reconcile.go:128`, `:220` and `reconcile_test.go:274`, and all three are covered.
  - `PATTERN-file-length`: broken. `Engine.Resume` is in `lifecycle.go`, which the ratchet lists, and the card adds code there with no offsetting cut (F1).
  - `strand.go` headroom: at risk (F3).
- **Card 2**
  - Test seams: held. No test reflects over `Engine`'s fields.
  - Tier tags: held. The new subtest is tier0 with fake tmux.
  - Docs: held. `doc.go` is edited.
  - Card order: held.
  - `strand.go` headroom: at risk (F3).
- **Card 3**
  - Test seams: held. `tenterSeams.required` has no reflective test.
  - Tier tags: held. It adds rows to existing tier0 tests.
  - Docs: held. `doc.go` is edited.
  - Card order: held.
  - File length: held. `tenter.go` is 508 lines and not ratcheted.
- **Card 4**
  - Test seams: held. `Options`, `Request` and `Response` have no reflective seam test.
  - Tier tags: held. It adds rows to an existing test.
  - Docs: held. `creelengine/doc.go` and `docs/overview.md` are covered.
  - Card order: held. A nil `Broker` refuses broker verbs until card 9 wires it.
  - File length: held. `server.go` is 718 lines.
- **Card 5**
  - Docs: held.
  - Card order: held. `RunDeps` has no caller until card 8, but `cmd/lym/testonlycode_linux_test.go` is upkeep-only, so no card gate fails.
- **Card 6**
  - Tier tags: held. The new `TestDecide` file names one tier, tier0.
  - Docs: held. It creates `doc.go` and covers the overview line.
  - Card order: held. Its exported functions are unreached until cards 7 and 9; the guard is upkeep-only.
  - `PATTERN-lym-files` background (lines 100–102): held. The card adds `request.json` beside the prompt and result, which the background does not contradict.
- **Card 7**
  - Docs: held. The runproc doc sentence change is listed. A new role that does not join `subjectPassSpared` falsifies no doc text: `runproc/doc.go:8-10` names HubOwner roles but says nothing about sparing them.
  - Card order: held. `creelengine.BrokerPeer` comes from earlier card 4 through a Uses ref.
- **Card 8**
  - Tier tags: broken. It plans one tier0 test and one tier1 test but names no file for either (F2).
  - Docs: held. The `resolvePersistentPreRun` comment, `loomcli/doc.go` and `docs/overview.md` are covered.
  - Card order: held. Cards 2, 3, 5 and 6 come earlier.
- **Card 9**
  - Test seams: held. `TestDaemonOptions_FallBackAfterTheModulesStaleBound` is not reflective.
  - Docs: held. The `creelcli` and `creelengine` docs are extended.
  - Card order: held.
- **Card 10**
  - Tier tags: held. `dobbydeps_test.go` is tier0 throughout (`tiergate.Require(t, 0)` at lines 34, 77 and 116).
  - Docs: held. `beamcli/doc.go` is extended, and `PATTERN-closed-area:23-27` stays true because the dobby runs on the host.
  - File length: at risk (F4).

**Findings**

- **F1 — BLOCKING, consistency**
  - Location: `_lym/plan/01-reed-record-bound-panes.md` (`internal/reedengine#Engine.Resume`).
  - Summary: card 1 adds the restore step, its Info log and its save to `Engine.Resume` in `internal/reedengine/lifecycle.go`. That file is 1278 lines and the ratchet lists it at 1278, so it may only shrink. The card states no cut that offsets the growth and no lowering of the entry, which breaks `PATTERN-file-length`. The fix: card 1 moves code out of `lifecycle.go` (for example, the restore step into a helper in `identity.go`) so the file's net change is zero or negative, and lowers the ratchet entry if it shrinks.
  - Evidence: `cmd/lym/filelength_test.go:51` (`"internal/reedengine/lifecycle.go": 1278`); `wc -l` gives 1278; `Engine.Resume` is at `lifecycle.go:775`.
- **F2 — MEDIUM, consistency**
  - Location: `_lym/plan/08-loom-broker-runner.md` (its two tests).
  - Summary: `TestBrokerRunCmd_RecordsAResultForEveryEnd` is tier0 and `TestBrokerRunCmd_RecordsAKindsRefusal` is tier1, and the card names no test file for either. `PATTERN-test-speed` requires every test function in a file to name one tier, so two tiers in one new file fail `tierlint` at the card gate. The fix: the card names two files, one per tier, as the repo's `*_integration_test.go` files already split tier1.
  - Evidence: `pattern/PATTERN-test-speed.md:25` ("The functions of one test file name one tier"), `:133`; `internal/loomcli/bootstrapheal_integration_test.go:26` uses `newWiredPairFixture` in its own file.
- **F3 — LOW, design**
  - Location: `_lym/plan/01-reed-record-bound-panes.md` and `_lym/plan/02-reed-record-pane-ops.md` (`internal/reedengine/strand.go`).
  - Summary: card 1 adds restore calls to `AddStrandUnless` and `reclaimDeadNameLocked`, and card 2 adds a record-pane branch to `RemoveStrand`, all in `strand.go`. That file is 949 lines against the 1000-line cap, and neither card gives a line budget or names where its new code goes, so together they can cross the cap.
  - Evidence: `wc -l internal/reedengine/strand.go` gives 949; `pattern/PATTERN-file-length.md` caps a file at 1000 lines.
- **F4 — LOW, design**
  - Location: `_lym/plan/10-dobby-creel-restart.md` (`plan:internal/beamcli#ensureCreelWhileTenting`).
  - Summary: the card names no file for the new helper. Its neighbour `ensureSlackRelay` lives in `dobbydeps.go`, which the ratchet lists at 1328 and which may only shrink, so a helper placed beside it breaks `PATTERN-file-length`. The fix: the card puts the helper in `dobbyprime.go` (174 lines, not ratcheted), beside `primeTick`.
  - Evidence: `cmd/lym/filelength_test.go:31` (`"internal/beamcli/dobbydeps.go": 1328`); `internal/beamcli/dobbydeps.go:1095` (`ensureSlackRelay`).

No throwaway repositories were created.

**Tool calls**
1. Grepped for reflective seam tests and the test-only-code guard: the reading manifest held neither.
2. Read `cmd/lym/testonlycode_linux_test.go`'s header and `pattern/PATTERN-test-only-code.md`: needed to know whether a card that adds functions only a later card calls fails its own gate (it does not; the guard is upkeep-only).
3. Grepped the pattern backgrounds (reed-panes, child-processes, lym-files, cli-cobra, closed-area, agent-addressing): needed for doc text the cards could falsify.
4. Read the broker bullets of `PATTERN-lym-files`, `PATTERN-sole-parsers`, and the `creelengine` and `creelcli` doc lines: doc-falsification check.
5. Grepped `PATTERN-test-speed`'s tier rules and the tiers of neighbouring tests: needed for the one-tier-per-file rule.
6. Checked line counts, the file-length ratchet list, and the callers of `planReconcile` and `ownWindowsHoldingNoStrand`: needed for the ratchet and the card-order check.
