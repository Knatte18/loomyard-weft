```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end through one concrete case, and check its end state against the decision's own stated purpose.

**Findings**

- **MEDIUM — D9 (with the D8 executor seam).** The seam is handed an environment that already contains the session environment, so "the session environment is never sent" fails unless the seam rebuilds the environment from its parts.
  Evidence: `run.go` builds `env := gateEnv(os.Environ(), hubEnv)` and sets `request.sessionEnv = os.Environ()`. `runTierCommands` then appends the tier env and `WithTestCacheOff` before `runInvocations`, which is where the Notes place the seam.
  The record does not say which pieces the farm form takes: the hub env, the tier env, the run marker, the test-cache-off flag and the enclosing-gate removal. It also does not say which pieces it drops.

- **MEDIUM — D7/D8 (command rendering).** The record has the caller render commands against the farm's run directory. But the tier's `dir` key, the default anchor dir and `{test_targets}` all come from local work.
  `tierTestTargets` runs `go list` in the local module dir, and `resolveRunDir(request.root, invocation.dir)` resolves against the local root.
  A `dir` set as an absolute path in the hub file, or any hub `env` value that names a local path, reaches Septim unchanged and points at Neve's filesystem.
  The record states no rule for re-rooting a path or for refusing one.

- **MEDIUM — D14 (purpose "a lost farm costs one rerun, never a false red").** D7 checks free space only when a slot is granted.
  A second concurrent run, the test temp dirs or the growing `GOCACHE` can still fill the tmpfs mid-run. Tests then fail with ENOSPC, a result message arrives with failures, and the caller records a real red.
  The record has no full-root signal in the result message that would turn this into no-verdict.

- **MEDIUM — D10.** The trim runs only "when no run holds a slot". Under steady load, which is when the farm matters, the cache is never idle, so it grows until the tmpfs fills. That feeds the finding above.
  The bound needs a trigger that does not require full idleness, or a check at grant.

- **MEDIUM — D12.** The local expected wait is to come from "the waiters ahead of the call, from `gate status` data". But `gate status` shows no waiters or queue; exploration found it reads only Limits, Holders and Draining.
  The local pool is also not FIFO: waiters poll with `sleepPoll`, so "ahead" has no defined order.
  The step's input does not exist in the form D12 assumes. The wait records (`gateslot/wait.go`, `ReadWaits`) are the nearest source, and the record should name them along with an ordering rule.

- **LOW — D8 (prebuild).** `needsPrebuiltLym` and `prebuildLym` run inside `runInvocations` on the caller and add `LYM_PREBUILT_LYM` with a local path.
  If the seam sits around the command loop, the caller builds `lym` locally and passes a path that does not exist on Septim. D8 wants the prebuild on the farm, so the seam must sit above the prebuild.

- **LOW — D9 (loopback up).** The runner is exec'd with the farm user's uid mapped to itself, so execve clears its capabilities and it cannot bring `lo` up.
  The mechanism works only if the server passes CAP_NET_ADMIN as an ambient capability and the runner clears it before starting commands. The record does not state that step.

- **LOW — D2.** Heartbeats share the one connection with a 100 MB tar stream and output frames. The record bounds no frame size, so a heartbeat can wait behind one large frame long enough to trip the 15 s silence rule on Wi-Fi.

- **LOW — D4.** The server takes one `--token-file` for all of its `--dial` addresses, while D4 creates one token per caller machine. A second calling machine, which the full design allows, would need the same token or a token per dial.

- **LOW — guard step.** The batch key's guard step (`guardStepRun`) runs in the module dir as part of the call. D13 does not say whether it goes to the farm or stays local.

**Decisions walked**

| Decision | Case | Purpose |
|---|---|---|
| D1 | `lym gate farm run` reuses the tied child and guards from gatecli in the same binary | met |
| D2 | Farm dials Neve, the connection drops, the farm redials with backoff | met, with the frame-size gap |
| D3 | First gate call starts the listener and the farm connects within 30 s; that call runs locally | met |
| D4 | One token, mutual HMAC proof | met for one caller |
| D5 | `gate.farm.listen` empty on Neve: nothing goes to the farm | met |
| D6 | Farm on Go 1.26.7 against caller 1.26.8 is reported down; under mirrored networking the server stops at start | met |
| D7 | Tree with an untracked file is sent, `git init` runs, before/after untracked diff, the run dir is deleted | met; rendering gap above |
| D8 | Runner exec, guards, result message | met if the seam sits above the prebuild |
| D9 | Netns, environment, `RLIMIT_CORE` | not met as written: environment source and capability step |
| D10 | Cache under steady load | not met: the trim never fires |
| D11 | Implementer waiter gets the farm slot before an Other waiter | met |
| D12 | Busy local pool against an idle farm | local wait input missing |
| D13 | Card Verify line runs locally by inheriting the slot | met |
| D14 | Connection cut mid-run: one local rerun | met; a full tmpfs gives a false red |
| D15 | Old record with no Host reads as Neve | met |
| D16 | Setup doc | met |
| D17 | Glossary line | met |
| D18 | Board note | met |

**Tool calls**

- grep of `internal/gatecli/tierrun.go`, `run.go` and `gateslot/pool.go` for dir, env, prebuild and slot inheritance. My context held only the subagents' summaries, not where env is merged or where prebuild runs relative to the seam.
