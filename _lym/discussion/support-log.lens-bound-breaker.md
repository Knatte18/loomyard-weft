```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guarantees and claims about existing code, looking for counterexamples.

**Findings**

1. `MEDIUM` — D8 and D6: a runner that cannot execute leaves the farm reporting up, and every run then costs a local rerun.
   - The runner is the caller's own `lym`, and that binary is dynamically linked against glibc. Neve's `/home/knatte/go/bin/lym` is an ELF executable that loads `/lib64/ld-linux-x86-64.so.2` and libc. Its symbols need versions up to `GLIBC_2.34`, and it was built on glibc 2.43.
   - A rebuild on Neve that picks up a newer symbol version than Septim's glibc fails at exec on Septim, before any result message.
   - D6's hello checks protocol, Go, git and tmux, but never whether the shipped binary runs. Under D14 every tier then gets "no verdict" plus a local rerun, indefinitely, while `gate status` shows the farm up.
   - Fix: probe the shipped runner once per content hash, for example `lym gate farm run --probe`. A failure marks the farm down with its cause instead of costing every run a rerun.

2. `MEDIUM` — D9: "hub `env` module's and the tier's entries" drops environment that lym computes itself.
   - Today's env is built in more steps than the record names: `gateEnv` strips the strand and trace variables, strips `LYM_PREBUILT_LYM` and forces `withBuildServerOff`. `runTierCommands` applies `gateslot.WithTestCacheOff`, which puts `TestCacheOffFlag` into `GOFLAGS`. `run.go` adds the run marker.
   - If the farm gets only the hub and tier entries, the test-result cache is back on. The farm's warm `GOCACHE` then answers `(cached)`, which is exactly the artefact `septim-gate-measure.md` warns about. The farm's verdicts would no longer match local runs.
   - The rule should be: the caller sends the env it would run with, minus the session-inherited entries.

3. `MEDIUM` — D9: the order of the RAM redirections against the sent entries is unstated.
   - A hub `env` or tier `env` entry that sets `HOME`, `TMPDIR`, `GOCACHE`, `GOMODCACHE`, `GOFLAGS=-modcacherw` or `GOPROXY` would either override the RAM-root redirection or be overridden. The record does not say which.
   - An entry that wins sends writes to WSL2's disk, or `GOPROXY` to the network, breaking "a run stays in the farm's RAM root".
   - LoomYard's hub `env.yaml` sets nothing today, so this is a gap in the bound rather than a live break. The record should say the farm's redirections win, or that such keys are refused for farm runs.

4. `MEDIUM` — D12: medians per tier and host mix narrow and whole-tree runs, so the chooser can bias itself.
   - Counterexample: local `tier0` history is mostly narrow card gates, about 8 s (the study's median). The farm gets whole-tree `tier0` runs, about 17 s warm (bench run 9).
   - The farm's median then looks twice as slow, so the chooser keeps whole-tree runs on Neve, where they take 81 to 111 s. Fewer narrow runs reach the farm, and the bias holds itself in place.
   - The estimate needs to be keyed by scope, for example gate key or package count. Alternatively it can compare the two hosts only on records of like scope.
   - No-verdict farm records should also be left out of the median (D14 writes them with a host).

5. `MEDIUM` — D11 and D8: a dead gate client does not end its farm runner.
   - D11 ends the farm lease when the gate process's socket closes. D8 kills runners only when the whole connection is lost.
   - Counterexample: an agent's `lym gate test` is SIGKILLed mid-run. The lease frees and the farm grants the slot to the next waiter, but the old runner keeps running. The farm now runs more than `--slots` at once.
   - The listener must cancel the run by id when its client goes, and the farm must kill that runner before it releases the slot.

6. `MEDIUM` — D3: "exits when its binary is replaced" drops every in-flight farm run on each deploy of `lym` on Neve.
   - Replacing the binary is routine in LoomYard. Each replacement ends the held connection, and D14 turns every run in flight into a no-verdict attempt plus a local rerun.
   - The listener should drain instead: refuse new leases, exit once no farm run is active, and let the next gate call start the new binary.
   - Version skew is also unstated: an older `lym gate test` process talking to a new listener over the unix socket.

7. `MEDIUM` — D2: head-of-line blocking across runs on the one multiplexed connection.
   - If the listener's reader blocks while forwarding one run's frames to a stalled gate client, it stops reading the TCP stream. A stopped client could be one whose stdout pipe is full, or one paused while Neve suspends.
   - Heartbeats from the farm then go unread. After 15 s the connection is declared dead, and every other run on it loses its verdict.
   - The record needs per-run buffering or flow control, so that one slow client cannot stall the shared connection.

8. `MEDIUM` — D4: the bound "anyone holding the token" is too narrow.
   - Authentication happens once at connect, and the stream has no integrity protection afterwards. Anyone on the LAN who can inject into the TCP stream can send commands the farm will run, or read the tree, without the token.
   - The closed network is the real bound and should be named as such. The alternative is a per-frame MAC keyed from the handshake, which costs little.

9. `LOW` — D10: only `GOCACHE` is trimmed.
   - The shipped runner binaries and the prebuilt `lym` binaries are both kept in the RAM root by content hash. Every LoomYard tier sets `prebuilt_lym: true`, and edits to `cmd/lym` inputs produce a new hash on most trees.
   - At tens of MB each, over a day or more this fills tmpfs with `swap=0`. Both stores need a bound under the same trim.

10. `LOW` — D12 and D11: the move between queues can race with a grant.
    - The farm can grant at the moment the caller moves to its local queue. The record does not say the grant is released, so a farm slot sits idle until the lease times out or the socket closes.
    - The local "waiters ahead" estimate is also undefined. Local waiters poll with no FIFO order (`sleepPoll`), and non-tier holders have no tier median.

11. `LOW` — D14 against the existing `retryTier`: the bound "one local rerun per tier per call" does not say how it composes.
    - `retryTier` already reruns once on a runner crash, a shortage or slice pressure. A farm no-verdict attempt whose local rerun hits a runner crash could get a second local rerun.
    - The record should say whether the farm rerun uses up `retryTier`'s one retry.

12. `LOW` — D9 evidence: "WSL pipes cores to its capture program, which keeps dumps in `%Temp%\wsl-crashes`" is marked unverified in the study, but the record cites it as fact. The `RLIMIT_CORE=1` measure holds either way, so the record should cite it as the study's unverified claim.

13. `LOW` — D9: `RLIMIT_CORE` 1 covers the runner tree only, while the server process holds tree bytes in memory as it unpacks them. A crash of the server would probably not dump core under the Go runtime's default traceback, but the same limit on the server costs nothing.

14. `LOW` — D7: a file excluded only by the caller worktree's `.git/info/exclude` is never sent and not flagged locally. If a test writes such a file on the farm, it shows up there as a stray file, a failure only the farm produces. The farm's `git init` repository has no such exclude.

15. `LOW` — D3: two hubs on one machine with the same `gate.farm.listen` port collide, and the record says nothing about the second listener failing to bind.

**Claims attacked**

- D2 heartbeat and 15 s bound: broken (finding 7).
- D3 single instance under concurrent calls: holds, given the lock. Exit on binary replace: broken (finding 6). Refusing a second farm while one is up: holds; a restarted farm recovers once the 15 s silence ends.
- D4 token bound: broken (finding 8). Challenge-response against replay: holds.
- D5 opt-in and the machine switch: hold.
- D6 "a mismatched farm counts as down": broken for the shipped binary (finding 1). Closed-port probe: holds. Versions probed at start only: holds, with low risk from a tool upgrade without a restart.
- D7 `git init` with no commit keeping the stray check working: holds, since the check diffs untracked files before and after. Edge case in finding 14. Free-space check: holds, apart from a small race between two grants.
- D7 claim about `TestFailBatch`: holds.
- D8 guard parity through the caller's binary: holds. One-slot pool inheritance: holds. Runner end on lost connection: holds. Runner end on a lost client: broken (finding 5).
- D9 loopback-only namespace: holds on Neve, and the start probe guards Septim. The record does not say the runner needs an ambient `CAP_NET_ADMIN` to bring loopback up after exec; that is plan-level. Session env never sent: broken in effect (finding 2). Redirection precedence: gap (finding 3). `RLIMIT_CORE`: holds (findings 12 and 13).
- D10 cache bound: partly broken (finding 9). File proxy from `cache/download`: holds.
- D11 priority order and `slots: all`: hold.
- D12 per-host medians: broken (finding 4). Moving between queues: racy (finding 10).
- D14 one rerun: ambiguous (finding 11).
- D15 a record without `Host` reads as the caller's machine: holds, because run records live under the machine's own Bolt `.lym`.
- Constraint "`-trimpath` lets run directories share the cache": holds. The cgo dependencies sit at the fixed `GOMODCACHE` path.
- Constraint "the `PATTERN-gate-slot` rule holds unchanged": holds for the entry. The background's "the hub never runs more at once than its configured count" now means per machine. No `shared_build` tier exists in the hub, so that path is not reached today.

**Further tool calls**

- Ran `file`, `ldd` and `objdump -T` on Neve's `lym`, and `ldd --version`: the context lacked whether the shipped runner is static or glibc-bound.
- Read `gateslot.WithTestCacheOff` and `gateEnv`: the context named them but not what env they add or strip.
- Read the hub's `gate.yaml` for `shared_build`, `dir` and `prebuilt_lym`, and its `env.yaml`: the context lacked the hub's live tier settings and env entries.
