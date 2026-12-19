```yaml
lens: existing-paths
outcome: reported
```

## existing-paths findings

**BLOCKING: D2 puts farm decisions into `internal/gatecore/`, which `PATTERN-leaf-packages` says holds only decisions outside the farm.**
- `pattern/PATTERN-leaf-packages.md`, section `## internal/gatecore`, says it "Imports only the standard library and does no I/O" and holds "`lym gate test`'s decisions outside the farm".
- D2 moves the farm fallback outcome there: the placement machine and cause, the record outcome, the rerun cause and the tool-skip handling.
- The record does not name this departure, and `## PATTERN changes` is absent. The prompt says an entry cannot be waived silently.
- D2's bound of no `lymnet` import keeps the stdlib-only import check passing, so the scope conflict is what remains.
- There are two fixes:
  - Keep a leftover farm decision as an unexported pure function in `gatecli`, the way `farmRerunCause` and `choosePeerFarm` are kept.
  - Or declare a `changes` entry for the `gatecore` background.

**MEDIUM: D2's fact struct must carry farm outcomes as plain values, and the record does not say so.**
- `gatecore` imports only `cmp`, `fmt`, `path`, `slices`, `sort`, `strconv`, `strings` and `time`.
- The fallback outcome today joins values typed by `lymnet/farmcore`, such as `PeerChoice` and the attempt end, with `gatecli`'s `tierResult`.
- If the rule moves to `gatecore` anyway, its fact struct has to re-spell those as plain values, and `gatecli` must map between the two at the call site.
- The record is silent on that mapping, which is a second copy of farm state for the plan to discover. Fixing the first finding removes this one.

**LOW: D3's shared `gatecli` rig puts spawning helpers next to the helpers `tier0` tests call.**
- `PATTERN-test-speed`'s `tier0` purity scan reads only files of `tier0` tests. A `tier0` test that calls a `hubforge` seeder through `internal/gatecli/rig_test.go` (new) spawns git and the scan does not see it.
- An example is the folded `fixerRig` of `internal/gatecli/cardfixer_test.go`, which is `tier0`.
- D3's bound could add that `tier0` tests call only the rig's spawn-free helpers.

**Paths traced, per decision:**
- D1: `reportcli`'s integration tests drive the engine through `Open` on a real repository, and production stays unchanged. Survives.
- D2: `cmd/lym/farmroute_enforcement_test.go` allowlists `internal/gatecli/` as a package that asks for a farm run, and `gatecore` gains no `farmlisten` import. Survives.
- D2: `cmd/lym/daemonwakeups_test.go` lists `internal/gatecli/detachrun.go`, `internal/gatecli/detachfront.go`, `farmchoice.go`, `farmthrottle.go` and `pair.go` as scanned files. An extraction keeps their wait loops in place, so it survives as long as no loop moves. D2 extracts only decisions, so it survives.
- D2: the `PATTERN-leaf-packages` import check on `gatecore` survives under D2's bound. Its scope sentence breaks: the first finding above.
- D3: the `tierlint` rule for support files (no test function, no tier) holds for `rig_test.go`. Survives.
- D3: the `tier0` purity scan has the blind spot in the third finding.
- D3: the farm helpers moving into the Linux-only `farmrun` file have only Linux-only callers. Survives.
- D4/D5: `cmd/lym/testonlycode_linux_test.go`'s entry for `internal/proc.MemoryCapCoversTree` cites `gatecli`'s scope-only tests. The memory-cap tests are kept, so it survives. If the cut drops their call, the entry's reason goes stale, but `internal/proc` and `internal/reedengine` still call it.
- D4: `//lym:only` keys are read by the gate's `PartitionOnlyTests` path per test name. A merged step keeps its marker's key. Survives.
- D5: no `cmd/lym` guard or `gate.yaml` names a `gatecli` or `reportengine` test file or test name. Survives.
- D6: the redundancy run writes only its `-out` scratch file, and `docs/benchmarks/test-redundancy.md` stays untouched. Survives.
- D7: a `lym gate test --tier 1` call without `--gate` runs the `//lym:only finalize` and `upkeep` tests, per `PATTERN-test-speed`, so the whole package is measured. The `--slug` `latest` read matches the peers' records. Survives.
- D8: no `cmd/lym` or `pattern/` text names a removed test, except `PATTERN-gate-farm`'s rule about the SSH-user refusal, which D5 keeps. Survives.

**Tool calls:**
1. Grepped `cmd`, `internal`, `pattern` and config for paths of either package's test files, to find guards naming them. My context had no such search.
2. Listed the `cmd/lym` guards mentioning `gatecli` and `gatecore`'s imports. My context lacked `gatecore`'s import set and any leaf rule for it.
3. Read the `internal/gatecore` section of `PATTERN-leaf-packages.md` and the `gatecli` lines in the guards. My context had only the one-line index entry.
