```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points.** The answer key is the decision record alone; it has no `Added after Discussion` entries.
- G1: `shuttle.tenting` takes a third state, `shim`.
- G2: at `shim`, the git shim is on the agent's PATH.
- G3: at `shim`, git writes go through the broker.
- G4: at `shim`, there is no tenter confinement.
- G5: a hub can run on the shim first and turn the full tent on later.
- G6: the shim stays a convenience and never the boundary.

**Changes and the goal point each traces to**

| Change | Traces to |
|---|---|
| `TentingSwitch` type, its YAML reading, `ConfigValue`, `TentingShim` state, `tentingNow`, `template.yaml` | G1 |
| Existing `Tenting: true/false` test literals moved to the new type | forced by G1 |
| `ShimLine`, `launchWithShim`, `shimWrapper`, `EnsureGitShimDir` before the start | G2, G4 |
| `LYM_CODE_STORE`, `LYM_WORKTREE` and `LYM_GIT_SHIM_DIR` set on the pane line | G3 |
| `Unwrap` reading the shim shape, `cutTenterStart` split out, `wrapPaneLine` extracted, `reviveWithShim` | G2 and G5, for revival and switching |
| Host git policy check at a `shim` start, and the reworded `checkHostGit` error | forced by G3, since the broker's git runs under that policy |
| No shim in the prime | forced by G3, since the broker refuses every git request from the prime |
| `outside` parameter on `launchWithTenter`: no shim for an `OutsideTenter` run | forced by G3; the one production spec I saw set it is the orch's |
| `tenterRequiredError` taking the switch value | forced by G1 |
| `SetTenting` and `tenting-set` taking a `TentingSwitch` | forced by G1 |
| `shim` button on reed's bar and in the hub view, with state words, bindings, facts and tests | G1, G5 (the bar and view draw every state and write the switch) |
| `machinecli` and `machinesetup` counting `shim` as needing the kernel items | forced by G3, since the host git runs inside tenter |
| `requireTenting` refusal text naming `shim` | forced by G1 |
| `gitshim` and `gitshimcli` docs and help, `shuttleengine/doc.go`, the two `pattern/` files, `docs/hub-view.md` | forced by G1 to G4; the "never the boundary" wording carries G6 |

No change traces to nothing, so I found no unrequested scope.

**Goal points and what builds them**
- G1, G2, G4, G5 and G6: built by the changes above.
- G3: partly built. The session side is there, but the daemon upkeep the broker path relies on is not. See the finding.

**Finding 1**
- **Severity:** MEDIUM
- **Class:** scope
- **Location:** `internal/beamcli/dobbyprime.go:115`
- **Summary:** "Sends git writes through the broker" is only partly built, because nothing in the diff keeps creel's daemon up at `shim`.
- **Evidence:**
  - `internal/beamcli/dobbyprime.go:106-118`: `ensureCreelWhileTenting` returns without starting the daemon unless the state is `TentingOn`. Its doc gives the broker as the reason a daemon that exited on a binary replace "must therefore come back". That reason holds at `shim` too.
  - `internal/creelcli/brokerdial.go`, `BrokerClient`: the shim's client is built with a nil spawn, so it starts no daemon. It retries up to the keep-warm cap and then fails.
  - `internal/creelengine/brokercall.go`, `Client.Broker`: the failure text says the prime dobby starts the daemon on its next tick "while tenting is on", which never happens at `shim`.
- **Effect:** with the daemon down, a `shim` session's `git add`, `commit` and `reset` block and then fail until some untented creel verb starts the daemon.
- **What limits it:** a `shim` session runs untented, so any creel verb it or the orch runs through a spawning client brings the daemon back. That is why I rate it MEDIUM and not BLOCKING.
- **Fix:** have the dobby's tick also start the daemon at `TentingShim`, and update that function's doc and the `Client.Broker` text to match.

Tool calls: none. I created no throwaway repositories.
