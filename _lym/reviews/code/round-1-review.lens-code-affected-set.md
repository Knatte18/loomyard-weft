```yaml
lens: code-affected-set
outcome: reported
```

My lens: code-affected-set. I traced everything outside the changed lines that reads, calls, asserts or documents what the diff changes, and checked it against the repository's rules.

**What each change reaches, and whether it is covered**
- **`Farm.Down` now ranks before a protocol mismatch** (`State.DownReason` and `newRelay`): `state_test.go` gains a row for it. `relay_test.go:27` and the `AnotherProtocol` row still pass, since their farm has an empty `Down`. Covered.
- **`newDialer` gains an `updates` parameter; `serveOptions` and `serve` gain a return value and an argument:** their only callers are in `serve.go:338` and `cmd/lymfarm/main.go:145,151,174`. The test builds that use `connectionOn` are compile-checked by the gate. Covered.
- **New `farmwire.SwappedFlag`, which `farmwire/doc.go` and `pairing.go` declare frozen:** the test that pins the frozen constants, `StartScriptContract` at `pairing_test.go:132-138`, does not include it. **Not covered (F2).**
- **`farmserve.Run` now re-execs the process** (`restartAs` through `syscall.Exec`) on a swap and on a swapped start that puts the previous binary back: the repository's re-exec rule (PATTERN-child-processes, `selfexec/doc.go:23-24`, `proc/reap.go:18-23`) has no matching call in the new image. **Not covered (F1).**
- **New files in the install directory** (`.update-*` and `update.json`): their names live in `internal/lymdirs` (`FarmUpdatePrefix`, `FarmUpdateRecordName`), and the record is read and written through `internal/state`. Covered. The `path+".lock"` lock-path idiom matches existing use (`fabricengine/pendingteardown.go:36`).
- **Waits the diff adds** (the `closeAt` timer and the `await` channel select): neither is a periodic loop, and neither uses a `Ticker`. The declared list in `cmd/lym/daemonwakeups_test.go:73-77` needs no new entry. Covered.
- **New spawn** (`updater.probe`): it is logged before and after, and waited on through `cmd.Run`. Covered.
- **`Options.FarmBinary` on the caller:** it is wired in `gatecli/farm.go` from `selfexec.FarmBinary`, and documented in the `farmlisten` doc. Covered.
- **Package docs** (`cmd/lymfarm`, `farmserve`, `farmlisten`, `farmwire`, `lymdirs`): each is updated in the diff. The user-facing farm section of `docs/overview.md` (lines 1015-1022) still describes only the start script, the fetch and provisioning, with no update. **Not covered (F3).**
- **PATTERN-gate-farm's "only the tree … travel" clause:** it governs a gate tier run's files. The update is a separate exchange, like the bootstrap fetch that came before it, so the text is not contradicted. No finding.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit trailers:** the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: `leaseOn` → `leaseThrough` keeps its assertions, and the task fixes no bug.

**Findings**

- **F1 — BLOCKING, design.** `internal/farmserve/restart_linux.go:17-20` and `cmd/lymfarm/main.go:304-335`. The farm server re-execs itself, but the swapped start never calls `proc.ReapInheritedChildren` before it starts children of its own (the probe, runners, apt-get). PATTERN-child-processes says a process that re-execs itself calls it before it starts a child. `selfexec/doc.go:23-24` and `proc/reap.go:18-23` state the same contract: the new image keeps the old children but not the goroutines that waited on them. A runner or install still ending at the exec would be left unreaped. A grep finds the call only in `beamcli/cli.go:733`, `slackcli/wiring.go:397` and `orchcli/watch.go:176`, never in `cmd/lymfarm` or `internal/farmserve`.
- **F2 — MEDIUM, consistency.** `internal/farmwire/pairing_test.go:132-138`. `SwappedFlag` is declared frozen, because a server of one build passes it to a server of another (`farmwire/pairing.go`, the new constant's comment). Yet the frozen-contract subtest that pins `ServeMode`, `ProbeMode` and the exit codes leaves it out. A later rename would go unnoticed, and an older server's restart into the new build would then fail on an unknown flag (`serveOptions` calls `exitUnknown`, which exits 2). The fix is to add `farmwire.SwappedFlag` with its value `"-swapped"` to that subtest.
- **F3 — LOW, consistency.** `docs/overview.md:1015-1022`. The user-facing description of the farm listener and the start script does not mention that the listener now sends the farm its `lymfarm` when the builds differ, or that the farm swaps in that binary and keeps the previous one. Everything else in the change's documentation set was updated.

No throwaway repositories were created.

Tool calls:
1. A grep for `ReapInheritedChildren`, the `state` lock idiom, the daemon-wakeups declared list, the frozen-constant tests and the protocol-message assertions: my context held none of these callers or rule sites.
2. Reads of the `pairing_test.go` frozen subtest, `selfexec/doc.go`, `proc/reap.go`, and a docs grep: these were needed to confirm the pinned set and the re-exec contract.
3. A grep of the farm section in `docs/overview.md`: this checked user docs outside the diff.
