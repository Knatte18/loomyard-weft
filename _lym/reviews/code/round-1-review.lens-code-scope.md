```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens, which traces each diff change to a Goal point of the decision record and checks every Goal point is built.

**Decisions** (decision record alone: the `## Goal` points; the record has no `Added after Discussion` entries)
- G1: bring the `cmd/lym` tier1 run under the farm memory limit from the test side.
- G2: find which `cmd/lym` tests hold the binary's ~3 GB.
- G3: find which tests run the Go linker, and bound them. The candidates are `crosscompile_test.go`, `main_integration_test.go`, `tierpurity_test.go`, `spawnobservability_test.go` and `treesitterlink_integration_test.go`.
- G4: change no gate config.
- G5: if the test-side bound does not get the run under the limit, report the measured figures.

**Per change**
- C1, the GC target of 25, the restore and `debug.FreeOSMemory` (`cmd/lym/testonlycode_linux_test.go` hunks at lines 10, 69 and 90): traces to G2, which named the SSA load as the holder, and to G1.
- C2, `-ldflags=-w` on the cross-compile (`cmd/lym/crosscompile_test.go:58`): traces to G3, bounding the one test that runs the linker concurrently.
- C3, the `heavyMemoryTurn` mutex (`cmd/lym/memoryturn_test.go`) taken in both tests: traces to G1.
- No change is unrequested scope.

**Per decision**
- G1: C1 and C3 build it. Whether the whole run gets under the limit is not shown (F1).
- G2: C1 builds it, and the summary's "What holds the memory" section reports the finding.
- G3: C2 builds it. Of the candidates, only `TestBinary_…` through `lymbin.Build` is addressed, in the summary. The other three are left unstated (F2).
- G4: holds. The diff touches no gate config, and the summary says so.
- G5: the change builds it only partly (F1).

**Findings**

F1 — MEDIUM, class `scope`, at `_lym/landing/summary.md:41-45` (the "No run of the whole package was made after the change" paragraph).
- G1 asks for the whole `cmd/lym` tier1 run (binary plus children) under 4096 MB, and G5 asks for measured figures where the bound does not get there.
- The change offers only an estimate. Every figure is a per-test run, and the "about 3.0 GB" sum is not a measurement.
- So G1 is not shown met, and G5's figures are not supplied either.
- The handler's local run passed under `-p=4`, per the header of log `_bolt/.lym/gate/runs/20261214T152633Z-tier1-3989994.log`. The killed farm runs used `GOFLAGS=-p=16`, per the header of `_bolt/.lym/gate/runs/20261214T113545Z-tier1-2645478.log`, and the cross-compile's `go build ./...` inherits that through `os.Environ()` (`cmd/lym/crosscompile_test.go:60`).
- Fix: run `cmd/lym` tier1 whole on the farm at its `-p=16`, or under that GOFLAGS, and record in the change description whether the memory guard stayed quiet, with the run's log path. If it is killed, report the measured split, as G5 asks.

F2 — LOW, class `scope`, at `_lym/landing/summary.md:21-25`.
- G3 asks which tests run the Go linker, naming five unverified candidates.
- The change description accounts for `TestCrossCompileLinux` and the `lymbin.Build` behind `TestBinary_…`, but says nothing of the other three:
  - `tierpurity_test.go` and `spawnobservability_test.go` are tier0 token or AST scans that spawn nothing (`cmd/lym/tierpurity_test.go:112`, `cmd/lym/spawnobservability_test.go:117`).
  - `treesitterlink_integration_test.go` runs `go list` only, no link (`cmd/lym/treesitterlink_integration_test.go:45`).
- The goal's "find" step is left unreported for them.
- Fix: add one line to the summary saying those three run no linker, and why.

Tool calls: none. My inherited context held everything this lens needed. I created no throwaway repositories.
