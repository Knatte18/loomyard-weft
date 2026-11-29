```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision on one concrete case, end to end.

**List — each decision, the case used, purpose met or not**

- D1: `go run ./tools/deploy` installs `lym`, and the caller looks for `lymfarm` beside it. **Not met.** The deploy builds only `./cmd/lym` today (`tools/deploy/main.go:89`); D1 states the change, so this is plan work. But the record never says how `lymfarm` must be linked, which feeds the D2 finding.
- D2: fresh base distro, operator clicks the shortcut, the snippet fetches the server over `/dev/tcp`, then execs it. **Not met:** the first binary is never probed (F1), and a cut download stays installed for good (F2).
- D3: listener restarts on a new port, farm redials from the last connect's candidates. **Met.**
- D4: Neve reboots, the farm redials with backoff, the first opted-in gate call starts the listener. The first call runs locally, later calls reach the farm. **Met.**
- D5: honest farm against honest listener. **Met.** Attacker cases left to bound-breaker.
- D6: hub enabled, `lym gate farm pair` writes `gate.farm.listen`, and the hello carries 2 slots for 16 threads. **Met.**
- D7: caller rebuilt, `lym` and `lymfarm` both new. **Not met:** the build ids compared are not named (F3), slots granted while an update waits are not decided (F4), and `--probe` is not tied to D9's start probes (F5).
- D8: fresh WSL Ubuntu without `jq`. **Not met:** the install has no `apt-get update` before it (F6).
- D9: mirrored networking, the closed-port probe hangs, the server stops. **Met.**
- D10: tree with an uncommitted edit and an untracked file, then `git init` with no commit. **Met:** the stray-file baseline lists every non-ignored file, and `git status` works.
- D11: tier1 env through gateEnv, then the lease, then the run marker, then the runner. **Partly met:** the caller-local entries `LYM_GATE_SLOT` and `LYM_GATE_TEST_PID` pass unchanged (F7). The ambient-capability step does not fit together with the user namespace (F13).
- D12: tier1 with `{test_targets}` "computed on the caller" while the runner runs gaterun's "same code". **Not met:** where rendering happens (F8) and which side counts (F9) contradict each other.
- D13: farm with a cache under 8192 MB but `/dev/shm` free space under 4096 MB. **Not met:** the farm can stay busy with no trim (F10). `GOTOOLCHAIN` is also unset (F14).
- D14: call queued on the farm, its client killed, the runner cancelled, the slot freed after the runner exits. **Met.**
- D15: local expected wait counts "live Wait records of equal or higher priority". **Not met:** the Wait record has no priority and is kept per worktree (F11).
- D16: tier0 card call goes to the farm. **Met,** apart from the shared build step (F15).
- D17: farm attempt is cut mid-run, then reruns locally. **Not met:** the local slot and the stray-file baseline for that rerun are not decided (F12).
- D18: record without `Host` reads as the caller's machine. **Met.**
- D19 to D21: doc, glossary and board note. **Met.** The doc's missing `memory=` setting is part of F10.

**Findings**

F1 — MEDIUM, design, `decision-record.md:52` (D2) with `:118` (D7)
- Summary: the bootstrap fetches and execs a server built on Neve without any probe. D7's own rationale says a build linked against Neve's newer glibc may not start on Septim.
- Effect: a first install that cannot start leaves the farm down with no cause shown. The record also does not decide that `lymfarm` is built static (`CGO_ENABLED=0`), which would remove the risk.
- Evidence: `decision-record.md:118`; `tools/deploy/main.go:91` (lym is built with `CGO_ENABLED=1`).

F2 — MEDIUM, design, `decision-record.md:52` (D2)
- Summary: the snippet fetches only "when none is installed". A download cut part-way leaves a truncated binary, and every later start execs it and never fetches again.
- Fix: no length or hash check and no write-then-rename is decided; the record needs one.
- Evidence: `decision-record.md:52`.

F3 — MEDIUM, consistency, `decision-record.md:111` (D7)
- Summary: "When the server's build id differs from the caller's" compares `lymfarm`'s id with `lym`'s. Two different programs never share a build id.
- Effect: read literally, every connect sends an update, the 10-minute limit then marks the farm down for good. The comparison must name the `lymfarm` installed beside `lym`.
- Evidence: `decision-record.md:111-114`, `:44`.

F4 — MEDIUM, design, `decision-record.md:112` (D7) with `:176` (D12)
- Summary: the server "waits until it has no active run", but the record does not say whether it keeps granting slots meanwhile.
- Effect: if it keeps granting, the update never runs under steady load. Each runner meanwhile is the old build, which breaks D12's premise that the runner matches the caller's guard code.
- Evidence: `decision-record.md:112`, `:176`, `:182`.

F5 — MEDIUM, design, `decision-record.md:112` (D7) with `:138` (D9)
- Summary: `--probe` is never defined. A new binary can pass it, replace the old one, re-exec, then fail D9's start probes and stop.
- Effect: the working binary is already gone, and the farm stays down until the operator acts. That misses D7's stated purpose of keeping a working server.
- Fix: `--probe` must run at least D9's start probes.
- Evidence: `decision-record.md:38`, `:112-113`, `:138`.

F6 — MEDIUM, design, `decision-record.md:125` (D8)
- Summary: on a fresh base distro, `apt-get install` comes before any `apt-get update`. The install step has no refresh of the package lists and no non-interactive mode.
- Effect: the case D8 exists for, a fresh base distro without `jq`, can fail the install and mark the farm down.
- Evidence: `decision-record.md:125-126`.

F7 — MEDIUM, design, `decision-record.md:158-159` (D11)
- Summary: the env the caller sends carries `LYM_GATE_TEST_PID=&lt;caller pid&gt;` and may carry `LYM_GATE_SLOT=&lt;caller's local lock path&gt;`. Neither is in the runner's override list.
- Effect on the run marker: the process cap tags a run's processes by the caller's pid, so two callers with the same pid on one farm share a tag. One run's cap can then count or kill the other run's processes.
- Effect on the slot: D12's nested slot inheritance needs `LYM_GATE_SLOT` pointing at the runner's own pool.
- Evidence: `internal/gatecli/run.go:860-862`, `:880`; `internal/gatecli/watchdog.go:25`; `internal/gateslot/pool.go:554-561`.

F8 — MEDIUM, design, `decision-record.md:174-177` (D12)
- Summary: the record says the caller renders the commands and computes `{test_targets}`, and that the runner runs "the same code a local attempt runs". That code renders and narrows inside the attempt.
- Detail: `runInvocations` calls `tierTestTargets` and `renderTierCommand` itself, and narrowing reads the module dir.
- Fix: the record must decide which side renders and narrows, and how `internal/gaterun` splits that from running.
- Evidence: `internal/gatecli/tierrun.go:589-613`, `:744-759`.

F9 — MEDIUM, design, `decision-record.md:8`, `:180` (Goal, D12)
- Summary: the Goal keeps the counter on the caller, but the moved attempt code builds its results from its own counter.
- Detail: it computes `emptyTierFailure`, `slicePressure` via `failedBeyondKills`, the unfinished-tests line and `Failures` from that counter. The result message lists only exit, guard flags, stray files, the low-space flag and timings.
- Effect: `retryTier`'s `runnerCrash` and `stoppedOnSlicePressure` read inputs whose producing side is not decided.
- Evidence: `internal/gatecli/tierrun.go:135`, `:200-237`, `:473-483`.

F10 — MEDIUM, design, `decision-record.md:150` (D10) with `:188-189` (D13) and D19
- Summary: busy fires on free space under 4096 MB, and trim fires only on cache over 8192 MB. On a tmpfs smaller than about 12 GB, the cache can sit under its bound while free space sits under the floor.
- Effect: the farm then answers busy with no trim and stays idle. `/dev/shm`'s default size, half of WSL2's memory, is not recorded, and D19's `.wslconfig` sets no `memory=` and no tmpfs size.
- Evidence: `decision-record.md:150`, `:188-189`, `:256`; `docs/research/gate/septim-farm-study.md:230-231`.

F11 — MEDIUM, design, `decision-record.md:216` (D15)
- Summary: the local expected wait counts "live Wait records of equal or higher priority". Today's `gateslot.Wait` holds only Site, PID and Started, and lives under each worktree's own anchor.
- Effect: the chooser has no priority to compare and does not see the hub's other worktrees' waiters. The record states no change to the Wait record.
- Evidence: `internal/gateslot/wait.go:22-35`; `internal/gatecli/run.go:873`.

F12 — MEDIUM, design, `decision-record.md:238-239` (D17)
- Summary: `retryTier` calls the same attempt twice inside one `runWithSlots` lease, so a local rerun after a farm attempt runs under the farm lease with no local slot.
- Stray-file baseline: today the listing is taken before the first attempt. D12 has the caller run no local stray check, so the local rerun has no baseline, or one that blames the rerun for files local work wrote during the farm run.
- Evidence: `internal/gatecli/run.go:681-695`, `:722-748`; `internal/gatecli/tierrun.go:499-541`.

F13 — LOW, consistency, `decision-record.md:157` (D11)
- Summary: a runner that creates its own user namespace already holds every capability inside it, so the ambient `CAP_NET_ADMIN` the server grants is redundant, or else applies to the wrong namespace.
- Effect: the record does not settle which process creates which namespace, and the mechanism as written grants a capability the design does not need.
- Evidence: `decision-record.md:157`, `:167`.

F14 — LOW, design, `decision-record.md:159`, `:190` (D11, D13)
- Summary: the runner sets `GOPROXY` and `GOSUMDB` but not `GOTOOLCHAIN=local`.
- Effect: once `go.mod` gains a `toolchain` line, the `go` command inside the loopback-only namespace tries to download a toolchain and the run fails.
- Evidence: `go.mod` (`go 1.26`, no toolchain line today); `decision-record.md:159`.

F15 — LOW, scope, `decision-record.md:229-230` (D16)
- Summary: the record does not say where a tier's shared build step runs under a farm lease.
- Effect: as the code stands, `runBuild` would run locally inside the farm lease and use the caller's CPU with no local slot held.
- Evidence: `internal/gatecli/run.go:681-686`.

Tool calls:
1. Read the `gateslot.Wait` struct and `WaitDir`, and `tierTestTargets`: needed for the inputs D15 and D12 hand on, which the manifest held only as signatures.
2. Grepped `TestFailBatch`, to check what D10's no-commit `git init` must satisfy.
