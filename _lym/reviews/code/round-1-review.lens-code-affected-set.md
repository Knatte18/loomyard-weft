```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens: what the changes force outside the lines they touch.

**Per change: the affected set and whether it is covered**

1. **New `execkit` kit, which now imports `os/exec`.**
   - Covered: `internal/testkit/enforcement_test.go` `kitMayImport` and its new row, `internal/testkit/doc.go`, `cmd/lym/spawnobservability_test.go` allowlist.
   - Not covered: `pattern/PATTERN-test-isolation.md:203-227`, which lists the kits exempt from the `os/exec` ban. It names lymbin, testmain, tmuxkit and llmkit, each "exempt … alone", and gives no entry or bound for execkit (F1).
2. **Tier0 purity scan bans `execkit.Command` and `execkit.CommandContext`** (`cmd/lym/tierpurity_test.go` `bannedTokens`).
   - Not covered: `pattern/PATTERN-test-speed.md:123` still states the bar as `exec.Command` or `CommandContext` only (F2).
3. **Coverage spawn scan treats an execkit command of `go` as out of process** (`internal/testcover/spawnscan.go`).
   - Covered: the `ScanSpawns` doc and `spawnscan_test.go` rows.
   - Not covered: `pattern/PATTERN-test-speed.md:413` still lists the out-of-process references as lymbin, `os.Executable`, `os.Args[0]` and `exec.Command("go", ...)` (F3).
4. **Cost measurement now counts test commands and pollkit waits.**
   - Covered: `costkit.go` package doc, `testcost.Counts.Processes` doc, `PATTERN-test-speed.md` cost-baseline section (new bullet at 342-345), `PATTERN.md` entry, and stated baseline rises for each converted package (50 rises in `_bolt/.lym/gate/package-baselines.json`).
5. **Hermetic-git allowlist drops the file and package entries** (`cmd/lym/hermeticenv_test.go`). The dropped files no longer carry `exec.Command`; the stale-entry check is the gate's job. Covered.
6. **Rename `releaseLoopLockAfter` → `releaseLoopLockAfterProbeGrace`** (`internal/dobbyengine/loop_test.go`). Both callers (lines 467 and 522) are updated. Covered.
7. **Call sites converted from `exec.Command` to `execkit`.** No converted site passes git: I checked `runInDir` callers, the testmain argv tables and reedengine `startInPTY` callers. The remaining raw sites are `internal/proc` (import cycle, stated in the summary) and `internal/ideengine/menu_test.go`, whose `mustRunMenu` runs git only. Covered.
8. **Rubric checks.**
   - Stencil wording: no stencil changed.
   - Declared PATTERN changes: the directive declares none.
   - Commit messages and departures: no `Pattern-Departure:` trailer, and none needed for the items above.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `pattern/PATTERN-test-isolation.md:203-227`.
  The repository's rule document for the testkit `os/exec` ban still lists only lymbin, testmain, tmuxkit and llmkit as exempt. It gives no execkit exemption or bound, though the diff admits execkit in `kitMayImport`.
  Evidence: `pattern/PATTERN-test-isolation.md:207,218,222,225` against the diff's `internal/testkit/enforcement_test.go:265` and `internal/testkit/doc.go:9`.
  Fix: add an execkit bullet bounding it to building commands it never starts, refusing git, and counting each command.
- **F2 — LOW, consistency.** Location: `pattern/PATTERN-test-speed.md:123`.
  The tier0 bar's text names only `exec.Command` and `CommandContext`. The scan now also bars `execkit.Command` and `execkit.CommandContext`.
  Evidence: `pattern/PATTERN-test-speed.md:123` against the diff's `cmd/lym/tierpurity_test.go:85-86`.
- **F3 — LOW, consistency.** Location: `pattern/PATTERN-test-speed.md:413`.
  The coverage scan's list of out-of-process references names only `exec.Command("go", ...)`. The scan now also treats an execkit command of `go` as out of process.
  Evidence: `pattern/PATTERN-test-speed.md:413` against the diff's `internal/testcover/spawnscan.go:35-37,69`.

**Tool calls**
1. Grepped `pattern/`, `PATTERN.md` and the kit docs for the `os/exec` exemption list, "uncounted" and the banned-token wording, and read `PATTERN-test-speed.md:130-150` and `:330-365`. The manifest held no rule document that describes the kit exemptions or the tier0 bar.
2. Read `pattern/PATTERN-test-isolation.md:200-232` and grepped `pattern/` for the spawn-scan's out-of-process wording and the spawn-observability allowlist. I needed the exemption list's full text and the doc that describes `runsGoCommand`.

I created no throwaway repository.
