```yaml
lens: repo-invariants
outcome: reported
```

**repo-invariants: list per card**

- **Card 1 (lymdirs):** the single-declarer rule holds, and `doc.go` is extended. No test files. Held.
- **Card 2 (runproc):** the leaf import set holds. `doc.go` and the `EndSubject` doc are both listed. The test gains a row and keeps its tier. Held.
- **Card 3 (gate keys):** `ConfigSpec`, the configreg classification test and gateslot `doc.go` are all listed. No reflective seam test covers `Config`. Held.
- **Card 4 (child move):** gaterun gets no test file in this card, so it needs no TestMain yet. The child files reach nothing in gatecli beyond the exported names. Card order holds.
- **Card 5 (guards move):** gaterun's `testmain_test.go` is created in the same card as the moved tests, and PATTERN-daemon-wakeups, the `unboundedWaitFiles` list and gatecli `doc.go` are listed. No reflective seam test covers `testRequest`. Card order is **broken**: gatecli's remaining test still uses helpers that move out (finding 4).
- **Card 6 (prebuild/stray move):** hermetic git is already in place from card 5's TestMain. The `docs/research` mention of `internal/gatecli/prebuild.go` is a measurement report, so it is exempt. The tier file of the new tier1 test is unnamed (finding 5).
- **Card 7 (executor seam):** no `//lym:seam` or `envkit.NilSeams` test reflects over `execution`, so the new field needs no seam test. Held.
- **Cards 8 and 9 (farmwire):** TestMain is created. `heartbeat.go` exists when it joins `unboundedWaitFiles`. Held.
- **Card 10 (selfexec):** stdlib only, so the leaf allowlist holds. The external test package shares the package's TestMain. Held.
- **Card 11 (farmserve):** TestMain is created, and `dial.go` joins the wait list in the card that creates it. Held.
- **Card 12 (lymfarm, lymbin, farmkit):** **broken** on the Testkit Invariant scan, `internal/testkit/doc.go` and PATTERN-test-isolation (findings 1 and 2). The tier0 spawn ban also has a gap for farmkit (finding 6).
- **Card 13 (farmlisten):** TestMain is created. Mixing tier0 and tier1 tests in one file is a risk (finding 5).
- **Card 14 (deploy):** the drift guards read `lymMainPackage`, not the build call, so they hold. The tier1 test sits in a new file. Held.
- **Card 15 (listen):** **broken**: the hostname sole-source scan (finding 3), plus the tier-file risk (finding 5).
- **Card 16 (pair):** the detached listener is registered and logged. The tier-file risk applies (finding 5).
- **Card 17 (PATTERN-cli-cobra):** the declared change is carried. Held.
- **Card 18 (board note):** no invariant applies.

**Findings**

1. **BLOCKING** · consistency · card 12 (`internal/testkit/farmkit#Start`)
   - Summary: farmkit is a new kit whose non-test file must import `os/exec`, because `Start` returns `*exec.Cmd` and starts processes. `TestEnforcement_TestkitInvariant` lets `os/exec` through only for lymbin, tmuxkit and llmkit, so this card's own gate fails. No card edits the scan, `internal/testkit/doc.go` (which names the exempt kits as "lymbin, tmuxkit and llmkit"), or PATTERN-test-isolation's exemption list.
   - Evidence: `internal/testkit/enforcement_test.go`, `kitDeniedImports` and the `kit == "lymbin" || "tmuxkit" || "llmkit"` check; `internal/testkit/doc.go:9`; `pattern/PATTERN-test-isolation.md:185-188`.

2. **BLOCKING** · consistency · card 12 (`internal/testkit/lymbin#BuildFarm`)
   - Summary: card 12 widens lymbin to build `./cmd/lymfarm` and edits only `lymbin.go`'s package comment. PATTERN-test-isolation still bounds lymbin's exemption to the `go build` of `./cmd/lym` and running that binary, and no card edits it. That is a PATTERN-test-isolation violation.
   - Evidence: `pattern/PATTERN-test-isolation.md:186-188`; `internal/testkit/lymbin/lymbin.go:3-4`.

3. **BLOCKING** · consistency · card 15 (`internal/gatecli#farmCandidates`)
   - Summary: the production fill of `farmCandidates`' `hostname` seam is `os.Hostname()` in a gatecli production file. `TestSoleSource_NoOtherProductionFileReadsTheHostname` fails on any `os.Hostname(` outside `internal/machinename`. No card routes the host name through machinename or touches the scan.
   - Evidence: `internal/machinename/machinename_test.go`, `TestSoleSource_NoOtherProductionFileReadsTheHostname`.

4. **MEDIUM** · consistency · card 5 (`internal/gatecli#TestRunTierMemoryGuard`)
   - Summary: card 5 moves `memoryguard_test.go` and `watchdog_test.go` into gaterun. Those files declare package-level symbols the staying gatecli test still reads: `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath`, `testBinaryPID`. The same test also calls `memoryGuardLine` and builds a `proc.Process` with `testRunFlagPrefix`, and those stay unexported in gaterun. The Intent rescripts the seams but never says these helpers are redeclared or dropped, so gatecli's test build breaks at card 5 unless the implementer goes beyond the written edit.
   - Evidence: `internal/gatecli/tierrun_test.go:452,467-488`; `internal/gatecli/memoryguard_test.go:19-37`; `internal/gatecli/watchdog_test.go:21-27`.

5. **LOW** · design · cards 6, 13, 15 and 16 (test placement)
   - Summary: each card plans tier0 and tier1 test functions in one package but names no test file for either tier. The rule is one tier per test file, and `tierpurity_test.go` bars a `lymbin.` reference in a tier0 file, which the tier1 tests of cards 13, 15 and 16 make. A tier1 test placed beside the tier0 rows fails the tier lint. For card 6 the risk is `TestStrayLine` (gitkit) landing in the tier0 `prebuild_test.go`.
   - Evidence: `cmd/lym/tierpurity_test.go:79`; `pattern/PATTERN-test-speed.md`, "The functions of one test file name one tier".

6. **LOW** · consistency · card 12 (farmkit against the tier0 spawn ban)
   - Summary: farmkit starts processes, but neither `tierpurity_test.go`'s banned tokens nor PATTERN-test-speed's tier0 list names it. A tier0 file calling `farmkit.Start` passes the scan. The card keeps farmkit out of tier0 by prose alone ("imported by tier1 test files only"), with no scan entry.
   - Evidence: `cmd/lym/tierpurity_test.go:3,75-79`.

Tool calls:
1. Read `machinename_test.go`'s hostname scan, searched for `lym:seam` and `NilSeams` in gatecli, gateslot, deploy and runproc, and searched the repository for the moved gatecli paths. My context lacked the scan body, the seam markers and the doc mentions.
2. Read the drift guards in `tools/deploy/main_test.go`, the lymbin mentions in PATTERN and `internal/testkit/doc.go`, and `tierpurity_test.go`'s spawn sets. My context lacked those guard and doc texts.
