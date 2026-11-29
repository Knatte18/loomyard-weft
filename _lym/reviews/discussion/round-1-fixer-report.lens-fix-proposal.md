```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each review proposal the fixer carried out as written.

**MEDIUM: the runner's run marker as "its own run id" breaks nested-gate detection** (D11, from F7)
- Changed text: "it replaces the run marker `LYM_GATE_TEST_PID` with one of its own run id".
- The marker's value is read as a pid and checked for ancestry. A run id in its place makes every nested `lym gate test` on the farm read as top-level, so it starts its own CPU watchdog and memory guard inside the runner's guards.
- The runner should set it to its own pid inside the namespace, which already differs from the caller's.
- Evidence:
  - `internal/gatecli/run.go:173`: `watchdogApplies(..., os.Getenv(enclosingGateEnv), proc.IsAncestor)`
  - `internal/gatecli/run.go:176`: the same for `memoryGuardApplies`
  - `internal/gatecli/run.go:861`: the value is `strconv.Itoa(pid)`
  - `internal/gatecli/watchdog.go:23`: "carries the pid of the `lym gate test` that started go test"

**MEDIUM: a Septim set up wrongly makes every start fetch and delete good binaries** (D2 and D7, from F2, F6 and F11)
- `--probe` now runs every D9 start probe: swap, interop, drive mounts, closed port and namespaces.
- D2 fetches again whenever the installed and previous binaries fail `--probe`, and deletes any fetched answer that fails it.
- So with swap on, a probe failure caused by the machine looks like a bad binary. Each start fetches the binary from every candidate, deletes it and exits.
- No server ever connects, so the cause never reaches `lym gate status`. The snippet should tell a probe failure caused by the machine from one caused by the binary: stop and print the cause instead of fetching.
- Evidence: D7's "`--probe` runs every start probe of D9"; D2's "An answer that fails either check is deleted, never executed, and the snippet tries the next candidate".

**MEDIUM: under another caller's steady load the pending update never happens, and the D7 Bound does not say so** (D7, from F10)
- Changed text: "the server holds that caller's new requests ungranted … Once it has no active run, the server writes the binary".
- Grants go on for the matching caller, so under its steady load the server never reaches "no active run". The pending caller reads the farm as down indefinitely, not for "at most once per 10 minutes".
- The starvation F10 named remains. It is only moved from the swap to the down state, and the Bound claims a pacing it does not deliver.
- Evidence: the D7 Bound, "two callers of different builds swap the server at most once per 10 minutes, and each reads the farm as down while the other's build runs".

**MEDIUM: the tmpfs and VM sizes are picked without evidence, against the study's deadlock warning** (D10 and D19, from F14)
- Changed text: `size=16g` and `memory=24GB`, "sized for Septim's 30 GB".
- With swap at 0, the tmpfs may fill to 12 GB before the 4096 MB floor answers busy. That leaves about 12 GB for two concurrent tier builds and test runs, whose peak memory is unmeasured.
- The study warns that an oversized tmpfs can deadlock the machine. The record should derive the size or name it as an Open risk and a D21 trial item.
- Evidence:
  - `docs/research/gate/septim-farm-study.md:230-231`: "size it explicitly. An oversized tmpfs can deadlock the machine"
  - `docs/research/gate/septim-gate-bench.md:144`: "thread contention, memory and the tmpfs under two runs are untested"

**MEDIUM: the interop-socket probe may refuse a Septim set up correctly** (D9, from F6)
- Changed text: "or when the socket `WSL_INTEROP` names, or any socket under `/run/WSL`, answers a connect".
- Nothing establishes that `[interop] enabled=false` removes WSL init's `/run/WSL/*_interop` sockets, or the `WSL_INTEROP` variable `wsl.exe` hands the snippet.
- If they persist, the server never starts on a Septim set up as D19 says. Only the D21 trial would find it, and the farm would have no way forward but a code change.
- The probe should rest on the binfmt entry, which is what lets a run start a Windows program. Otherwise the record should state the socket behaviour as an unverified assumption.
- Evidence: D9's text, and no evidence line for this probe in D9 or D11.

**LOW: a port picked once by binding port 0 has no re-pick path** (D6, from F34)
- Pair writes `gate.farm.listen` only when it is empty, and the snippet carries that port.
- If another process later holds the port, the listener exits with a bind failure (D4). Neither pair nor any other step picks a new port, so the operator must edit the machine key and pair again, and no refusal names that step.
- Evidence: D6's "which `lym gate farm pair` writes when it is empty"; D4's "A listener that cannot bind its address exits with the cause".

Calls made:
- `grep enclosingGateEnv` over `internal`: to learn how the run marker's value is read, which my context did not show.
- `sed` on lines 226-234 of `docs/research/gate/septim-farm-study.md`: the study's tmpfs warning; my context held only a grep match line from it.
