```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens on the diff 18ba50b15..HEAD, held against the decision record's Goal and its two Added entries.

**Per decision (the Goal points and the Added entries), with the changes that build it**
- G1, the closed-port probe refuses within 1 s: C2 (`probeClosedPort`, `defaultRefuseWithin`) and C1 (`-test-closed-port`, `-test-refuse-within`). Built.
- G2, the namespace probe through the runner's own start steps: C3 (`runnerFlagProbe`, `probeArgs`, `startInNamespaces`, `RunInit` with `opts.Probe`) and C2 (`probeNamespaces`). Built.
- G3, the swap, `wsl.conf` interop and Windows-drive refusals read through one injected set: C2 (`Probes`, `probeSwaps`, `probeInterop`, `probeWindowsDrives`), C5 (`Options.Probes`) and C1 (the flags). Built.
- G4, cause lines: C2 (each probe's error names its cause and way forward) and C1 (stderr output). Built.
- G5, `wsl --update` on a failed seccomp step: C4 (`seccompWayForward`). Built.
- G6, a down farm's reason in `lym gate status`: none. Not built (finding 1).
- G7, `--probe` runs the self-check over a fixed token and every start probe, prints the handshake version, and exits 4 or 5: C1 (`probeCommand`, `exitMachine`, `exitBinary`) and C2 (`SelfCheck`, `selfCheckToken`). Built.
- G8, recordings of swaps, mounts and `wsl.conf` with source, date and version under `internal/farmserve/testdata`: C7. Built.
- Exports, the production readers of swaps, mounts and `wsl.conf`: C2 (`ReadSwaps`, `ReadMounts`, `ReadWSLConf` exported). Built.
- Added entry "Septim recordings for D9, D11 and the stand-ins": C7 (`septim-mounts`, `septim-wsl.conf`). Built.
- Added entry "Septim runs Ubuntu 26.04": nothing in this part's scope acts on it. The apt targets belong to the provisioning part. No change is needed.

**Per change, and what it traces to**
- C1, `cmd/lymfarm/main.go` (the `--probe` mode, exit codes 4 and 5, `serve` probing before start, the `-test-*` probe flags): G1–G4, G7.
- C2, `internal/farmserve/probe.go`: G1–G4, G7, Exports.
- C3, `launch.go`, `runsession.go` (refactored onto `startInNamespaces`), `namespace_linux.go` (`RunInit` probe exit; the parser moved to `Mount`) and `namespace_linux_test.go` (the rename to `Target`): G2. The refactor keeps one start path shared by runner and probe, which is how the probe runs the runner's own steps without a copy.
- C4, `sandbox_filter_linux.go`: G5.
- C5, `serve.go` `Options.Probes`: G3.
- C6, `internal/farmserve/doc.go`: forced by C2 and C3.
- C7, `testdata/probes/*` and `sources.yaml`: G8 and the Septim Added entry.
- C8, `probe_test.go` and `probe_integration_linux_test.go`: forced, since they test C1 and C2.
- C9, `farmkit/probes.go`, `ConnectFarm`, and `ProbeFlags` with `-test-root` added to the existing server starts in `farmlisten`, `gatecli` and the `ramroot` test: forced by C1. `serve` now probes, and the namespace probe needs the test mode.
- C10, `gatecli/pair.go` (the start script forwards `"$@"`) and `gatecli/doc.go`: forced by C1. `TestStartScriptInstallsAndStartsTheServer` must pass the test-mode and probe flags through the script. A shortcut passes no arguments, so production behaviour is unchanged.
- C11, `farm_integration_linux_test.go` reads the RAM-root log (commit 8a1f71031): forced by C9. With `-test-root` the server logs to the RAM root instead of stderr.
- C12, commit 28124b541's comment line breaks: neutral formatting inside the files C1–C9 change.

No change lacks a trace.

**Findings**

1. MEDIUM, scope. Location: `internal/farmlisten/state.go:71` (`State.DownReason`), together with the whole diff.
   - Summary: Goal point G6 ("and the down reason in lym gate status"; D9: "`lym gate status` shows a down farm's reason") is not built. A farm refused by a start probe never connects, so status shows the existing reason "no farm is connected; way forward: it connects once the farm machine's shortcut starts its server". That way forward is wrong for this case: the shortcut did start the server, and the server refused. The probe's cause never reaches the caller.
   - Evidence: `internal/farmlisten/state.go:79-80` holds the "no farm is connected" branch. No line of the diff touches `farmlisten/state.go` or `gatecli/status.go`. `_lym/landing/summary.md` ("Design decisions", fourth bullet) says the cause stays in the farm's window because "carrying the cause to the caller would need a protocol change, which this change does not make". That is the writer's own call; neither the board entry nor an Added entry records it.
   - Fix: leave the code in place and defer to the run's parent. The parent either rules that the existing reason plus the farm window meets G6, or files a board note for carrying the probe cause to the caller. The writer judged that this needs a protocol change, which the fixer cannot rule on.

No tool calls made.
