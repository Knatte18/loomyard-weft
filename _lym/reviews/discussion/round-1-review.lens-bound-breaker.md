```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guard, guarantee and claim about existing code in `decision-record.md` and report the ones that break, each with its counterexample.

**Claims attacked**
1. D2 bootstrap bound (serves only the binary, answers only a token-naming request): broken.
2. D2 "the server binary holds no hub code": broken for loomyard.
3. D5 mutual token proof and per-frame MAC: broken (reflection), unless proofs and MACs are bound to a role or direction.
4. D5 bound "token holder ≈ SSH key holder": broken (the token is readable inside WSL2 by the run user).
5. D7 "the probe keeps a non-starting build from replacing a working server": broken (the bootstrap has no probe, and the record's own glibc case means no first server starts).
6. D7 "a frozen-frame change needs a new pairing": broken (the snippet never fetches again once a server is installed).
7. D7 "the 10-minute bound stops two callers swapping the server": broken (it only slows the swap), and an update that waits for "no active run" can starve.
8. D7/D12 "the runner matches the caller's build": broken (build id is not defined, dirty builds compare equal, and the two-binary deploy is not atomic).
9. D10 start-time sweep "for leftovers of a killed server": broken (a second server instance deletes live runs).
10. D10/D13 free-space floor of 4096 MB and cache bound of 8192 MB: both rest on an unpinned `/dev/shm` size.
11. Goal/D11 "nothing leaves WSL2": broken for interop, automount and swap, which only the operator doc enforces.
12. D11 run-user isolation with several pairings: broken (one uid, shared run dirs and `GOCACHE`).
13. D11 sent env ("inherited unchanged entries left out", lym's own entries kept): broken (value comparison, and the run marker collides across callers).
14. D12 "server kills the runner's process group, frees the slot once the runner exits": broken (escaped daemons survive).
15. D12 path rewrite of env values: held for loomyard, whose hub `env.yaml` is empty.
16. D13/D17 "modules travel from the caller" and "never a false red": broken when the caller's module cache lacks a zip.
17. D15 "live Wait records of equal or higher priority": broken (a Wait has no priority field and is per worktree).
18. D15 "the detached front's cap takes the longer host figure": broken (`longWait` weighs whole calls, which span hosts).
19. Constraint "tests drive server and listener for real on one machine, no stand-in": broken for the root-only steps.
20. Constraint `PATTERN-lym-files` (temp root): broken by D11's `TMPDIR`.
21. D4 drain bound: held.
22. D3 frame cap and per-run buffer: held.
23. D9 closed-port and namespace probes: held.
24. D11 `RLIMIT_CORE` 1 for piped dumps: held, since the hard limit can't be raised unprivileged.
25. D14 a grant reaching a cancelled request is released: held.
26. D17 one local rerun per tier: held.
27. D10 `TMPDIR` under 32 characters: held as stated; how much `sun_path` room is left is not measured.
28. Support log "a token per pairing" against D2 "the hub's farm token": broken.

**Findings**

- **BLOCKING, design, D2 (`decision-record.md:48-57`)**: the bootstrap's bound covers only what the listener sends, not what the snippet accepts.
  - The request names the token in cleartext over `/dev/tcp`, and D5 says the stream is unencrypted, so anyone watching the LAN learns the token that D5 treats as SSH-key-grade.
  - The snippet runs as `wsl -u root` and execs whatever binary the first answering candidate (host name, `.local` name) returns. Nothing checks the binary's length, hash or signature, so a host answering a candidate name gets root on Septim.
  - Fix: prove the token by challenge-response in the bootstrap too, and check the fetched binary against a digest carried in the pairing.

- **BLOCKING, design, D5 (`decision-record.md:89-90`)**: "each end proves the pairing's token to the other with an HMAC-SHA256 challenge-response" does not bind the proof to a role.
  - Reflection: a fake listener at a candidate address sends the farm's own challenge back, and the farm's answer is the proof the fake needs.
  - Once it passes as the caller, D7 lets it send a binary that the root server runs.
  - The same gap applies to frame MACs "over its sequence number and body": no direction or header binding is stated, so an on-path host can retag a run id or reflect frames.
  - Fix: bind each proof and MAC to the role, the direction and the whole frame header.

- **BLOCKING, design, D7/D2 (`decision-record.md:112-118`, `52`)**: the probe protects only the update path.
  - D7's own rationale says a caller build "linked against glibc" from Neve's newer Ubuntu "may not start on Septim". That is exactly the bootstrap case, which execs the fetched binary with no probe.
  - If `lymfarm` links glibc, no server ever starts, and every later update fails its probe. `tools/deploy` pins `CGO_ENABLED=1` for `lym`, and the record does not say how `lymfarm` is linked.
  - A partly fetched binary is "installed", so every later start execs it again. The snippet fetches only "when none is installed".
  - Fix: decide that `lymfarm` is built static (`CGO_ENABLED=0`) and pin it with a test. Probe or verify the bootstrap binary, and fetch again when the installed one fails.

- **BLOCKING, design, D7 bound (`decision-record.md:116`)**: "a frozen-frame change needs a new pairing" has no working path.
  - The new pairing's snippet "execs the farm server installed in WSL2". The old, incompatible server stays installed and is never fetched again.

- **BLOCKING, design, D10/D2 (`decision-record.md:149`, `52`)**: the start-time sweep "for leftovers of a killed server" assumes one server per WSL2.
  - Nothing makes the server single-instance. A second shortcut start (a second pairing, or a double click) execs a second server.
  - That server's sweep deletes the first server's live run directories under `/dev/shm/lf`.
  - The two servers each advertise "two slots per 16 hardware threads", and each trims the shared cache.
  - Fix: decide a single-instance lock, and decide how a further pairing joins a running server.

- **BLOCKING, design, D11 (Constraints `decision-record.md:281`, `PATTERN-lym-files` Temp root)**: "No code hands a child a TMPDIR that is not a run directory."
  - The runner sets `TMPDIR` to a RAM-root directory that is not an `internal/lymtemp` run directory.
  - Fix: name the run's `lymtemp` run directory as the `TMPDIR` the commands get.

- **MEDIUM, design, D12 (`decision-record.md:181`)**: "the server kills a runner's process group … frees the slot only once the runner has exited".
  - Locally, `runTiedChild` also kills "every process that carries the child's marker … a test host in a session of its own" (`internal/gatecli/child.go:46`, `96`).
  - That sweep runs inside the runner, so it dies when the runner is killed. Escaped tmux servers and detached `lym` daemons survive, the slot is freed, and they go on using CPU and RAM.
  - Fix: a PID namespace or cgroup per runner, killed whole.

- **MEDIUM, design, D11 (`decision-record.md:158`)**: the sent run marker `LYM_GATE_TEST_PID=&lt;caller pid&gt;` (`internal/gatecli/run.go:860`, `processcap.go:94`) is unique only per caller machine.
  - Two callers with equal pids make one farm run's process cap count and kill the other run's processes, since all runs share one uid and `/proc` environ is readable.
  - "Every entry it inherits unchanged from the session left out", read by value, also drops a hub `env` entry whose value equals the session's.
  - Both give a false red that the "one local rerun" bound does not cover.

- **MEDIUM, design, D11/D5 bound (`decision-record.md:94`, `156`)**: every pairing's runs share one run user, readable run directories and one `GOCACHE`.
  - A token holder of hub X can read hub Y's concurrent tree and cache, and write into it.
  - The record also never says how the pairing reaches the server or what mode the install directory has. If the token goes in argv, the run user reads it from `/proc/&lt;pid&gt;/cmdline`.
  - Fix: decide a uid per pairing, or state the bound. Keep the token out of argv, and make the pairings file root-only.

- **MEDIUM, design, Goal/D11/D19 (`decision-record.md:9`, `256`)**: `swap=0`, `[automount] enabled=false` and `[interop] enabled=false` are enforced only by the operator doc.
  - The network namespace does not cover path-based unix sockets such as WSL's interop socket. Without a mount namespace the runner sees `/mnt/*`.
  - D9 probes neither. A misconfigured Septim silently breaks "nothing leaves WSL2".
  - Fix: probe each at server start and refuse, as D9 does for networking.

- **MEDIUM, design, D7 (`decision-record.md:112`, `114`, `118`)**: "at most one update per 10 minutes" stops nothing.
  - Two callers of different builds still swap the server every 10 minutes, and between swaps the other caller's farm is down.
  - "Waits until it has no active run" holds no grants back, unlike D13's trim. Under one caller's steady load, the other caller's update never happens.

- **MEDIUM, design, D7/D12 (`decision-record.md:111`, `176`)**: the record never defines "build id".
  - The repo's identity is `buildvcs` revision plus a modified flag (`internal/buildvcs/buildvcs.go:19-20`). Two dirty dev builds of different trees compare equal, so the runner can carry another tree's guard code. Go's own binary build id is never equal between `lym` and `lymfarm`.
  - D1's "same step" installs two binaries by two renames (`tools/deploy/main.go:9`, `88`), which is not atomic: a listener started between them sends a mismatched `lymfarm`.

- **MEDIUM, design, D15 (`decision-record.md:216`)**: "the live Wait records of equal or higher priority".
  - `gateslot.Wait` holds only Site, PID and Started (`internal/gateslot/wait.go:22-30`), and `WaitDir` is per worktree anchor (`wait.go:32`).
  - A call can neither rank waiters by priority nor see other worktrees' waiters.
  - Fix: decide that Wait gains a priority, and decide the hub-wide read.

- **MEDIUM, consistency, D15 (`decision-record.md:221`)**: "the detached front's wait cap … takes the longer of each host's figure".
  - `longWait` measures whole calls by call id, from earliest start to latest end (`internal/gatecli/detachfront.go:506-539`).
  - A call can run `tier0` locally, `tier1` on the farm and a no-verdict rerun locally, so there is no per-host figure. Nothing says a no-verdict record is left out of `ranEveryListedTier`.

- **MEDIUM, design, D13/D17 (`decision-record.md:191`, `243`)**: "sends the `cache/download` entries … from its own module cache" assumes the caller holds every zip.
  - After a module-cache clean, or for a module needed only on the farm's graph, the farm build fails under `GOPROXY=file://…`, `-mod=readonly`.
  - That ends with a result message, so it is recorded as a failed tier. This breaks "never a false red".

- **MEDIUM, design, D10/D13 (`decision-record.md:150`, `188`)**: the 4096 MB floor and the 8192 MB bound both live in `/dev/shm`.
  - Its size (tmpfs defaults to half of memory; see the study's oversized-tmpfs deadlock warning, `septim-farm-study.md:230-231`) is neither recorded for Septim nor set by D19's doc.
  - The two bounds' fit, beside test memory with `swap=0`, is unpinned.

- **MEDIUM, design, Constraints (`decision-record.md:284-285`)**: "tests drive both for real on one machine; no stand-in is needed" fails for the root-only steps.
  - D11's server runs as root, creates a run user, setuids and grants ambient `CAP_NET_ADMIN`. A non-root `tier1` test can do none of these, yet the D1, D7, D8, D10 and D11 criteria start "a real farm server".
  - The cited evidence, unprivileged `unshare -Urn` on Neve (`decision-record.md:167`), pins a different mechanism.
  - Fix: decide a non-root test mode and the seam for it, or the tier and prerequisite for these tests.

- **LOW, consistency, D2 bound (`decision-record.md:56`)**: "the server binary, which holds no hub code". For loomyard, `lymfarm` is compiled from the hub's own tree (D1 shares `internal/gaterun`).

- **LOW, consistency, D2 against the support log (`decision-record.md:50`; `support-log.md:56`)**: D2 creates "the hub's farm token … if none exists", which is one per hub. The support log says the lens finding was "fixed in D2 and D3, a token per pairing".

Tool calls:
1. Grepped test files for `ls-files`, read `internal/gateslot/wait.go`'s struct, `ReadWaits` and `WaitDir` callers, `internal/buildinfo` and the hub `env.yaml`. I needed the Wait record's fields, the build identity and the hub env values, which the manifest lacked.
2. Grepped for `buildvcs` identity and for guard tests that read the module's git. This checked what "build id" can mean, and whether no-commit trees break guard tests; they don't, so I raised no finding there.
3. Read `internal/gatecli/child.go`'s tied-child kill and `processcap.go`'s `runMarker`. I needed how leftovers are killed and how the run marker is matched, one hop past the manifest.
