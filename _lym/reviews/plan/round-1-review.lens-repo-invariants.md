```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams (reflective seam tests, one tier per new test file), doc text the card falsifies (package `doc.go`, `PATTERN.md`, `pattern/`), and card order against each card's own gate.

**Per card: invariants checked**
- **Cards 1–5** (dobbyengine rule files): the new production files import only `pauserecord`, `time`, `boardengine` and this package's own types, all on `dobbyengineAllowedImports`, so the stale-allowlist scan still holds. No `doc.go` line names the moved inline code, and the ratchet does not apply. Held.
- **Card 6:**
  - Seam: no reflective test covers `dobbyengine.Deps`. `beamcli`'s `reflect` uses are only `DeepEqual`, and no `EverySeam`-style test exists over `Deps`. Held.
  - Doc: `doc.go:36-37` ("A lock that stays held returns ErrDobbyRunning") stays true. Held.
  - Length: `loop.go` (998) is not on the ratchet and shrinks. Held.
- **Card 7:** `rig_test.go` is a support file with no test and no tier, as `PATTERN-test-speed.md:33` requires. Its members keep their names, so card order holds. Held.
- **Card 8:** `stallchain_test.go` and `knockoff_relay_test.go` have no build constraint, no `time.Sleep`, no `execkit`/`tmuxkit` and no git import, so the `tier0` purity scan passes. Held.
- **Card 9:** the hold is a named const of 100 ms, below the 1 s sleep flag. No `pattern/` file cites `loopLockHoldTime` or `releaseLoopLock*`. Held. The card names no file for the two new flows; any `tier0` test file holds them.
- **Card 10:** it lists the three `pattern/` backgrounds that cite this package's tests. Held.
- **Cards 11–12:** no field is added to a struct `TestWire_EverySeamFilled` scans. `dobbyreads.go` is not on the ratchet. Held.
- **Card 13: BROKEN** (ratchet entry, below).
- **Card 14:** `TestBattenCLI_ActsOnEachMovedRule` has no file named. If it lands in `rig_test.go`, that file stops being a support file and must name `tier0`, against the card's text that `rig_test.go` is support-only. Otherwise held.
- **Card 15:** a `hubforge.Registration` is a package var (`flowrig_integration_test.go:45-76`) with no `TestMain` listing, so `bareHub` needs no edit to `testmain_integration_test.go`. Held.
- **Card 16:** it lists `pattern/PATTERN-pair-remote.md`. `deploy_integration_test.go` keeps its `//go:build !windows`, a platform term the rule allows. Held.
- **Card 17:** it lists `PATTERN-pair-remote.md` and `PATTERN-run-fsm.md`. Held.
- **Card 18: BROKEN** (ratchet entry, below).
- **Card 19:** `create.go` and `teardown.go` are not on the ratchet, and the error types are this package's own. Held.
- **Card 20:** `rig_test.go` is support only. `TestToldGeometryInvariant_AllowlistOnly` scans production imports, so the card's claim that the rig passes the import scan is moot but harmless. Held.
- **Cards 21–22:** no `pattern/` file cites a battenshed test (my grep agrees). Held.
- **Card 23:** the preamble shape stays what `researchpreamble_test.go` checks. Held.

**Findings**

1. BLOCKING · decision · `_lym/plan/13-batten-arm-rules.md` and `_lym/plan/18-shed-innerrun-rules.md`
   - Summary: both cards shrink a file on the ratchet (`arm.go` 1106, `innerrun.go` 1225), but neither lists `cmd/lym/filelength_test.go`. The ratchet test fails whenever a listed file falls below its entry, so neither card can pass its gate as planned.
   - Evidence: `cmd/lym/filelength_test.go:25` ("A listed file may only shrink: its entry is lowered to its new count as it does"), `:85` (failure "under its ratchet entry of %d; lower the entry to %d"), `:28` and `:30` (the entries). The test case `ListedShrankStillPastCap` at `:135` shows it.
   - Why `decision`: the decision record's Scope puts any other package's tests out of scope, and this file is `cmd/lym`'s test. `PATTERN-file-length` makes the edit necessary, and a constraint wins over the prompt.
   - Fix: add `cmd/lym/filelength_test.go` (the ratchet map) to each card's Edit list, lowering each entry to the file's new count, and have the parent record that this edit is allowed.

2. LOW · consistency · `_lym/plan/14-batten-tier0-rig-wiring.md`
   - Summary: the card creates `TestBattenCLI_ActsOnEachMovedRule` without naming its file. The only file the card creates is `rig_test.go`, which it calls support-only with no tier, and a support file holds no test function.
   - Evidence: `pattern/PATTERN-test-speed.md:33`.
   - Fix: name the test's file, for example a new `tier0` test file, or say it lands in an existing `tier0` file such as `run_test.go`.

**Tool calls**
1. Grepped for reflective tests over `dobbyengine.Deps` and read `doc.go` lock and file text: my context held no seam-test search outside the three packages.
2. Read the import allowlists in the two `seam_enforcement_test.go` files, `doc.go`'s lock lines, and `pattern/` mentions of the loop helpers: my context lacked the allowlist contents.
3. Checked imports, sleeps and spawns in `stallchain_test.go` and `knockoff_relay_test.go`, and battencli's template registration: needed for the `tier0` purity scan and card 15's registration.
4. Read `flowrig_integration_test.go:36-76` and searched for committed per-package cost baselines: needed to see how registrations work and whether a baseline gates the tier move.
5. Read the ratchet semantics in `cmd/lym/filelength_test.go`: needed to learn whether a shrinking listed file breaks the ratchet.

I created no throwaway repository.
