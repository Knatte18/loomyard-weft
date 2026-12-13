```yaml
lens: existing-paths
outcome: reported
```

# Lens: existing-paths

I traced the paths that already run against the state D1, D2, D3, D5, D6, D8, D9 and D10 introduce or change. Two paths undo a decision and the record says nothing about either; one more misstates a claim.

**Findings**

1. **BLOCKING — D1, D3, D5/D6, D8: `lym claude run` and `lym claude login` sessions lose `git commit` entirely.**
   - `internal/claudecli/machine.go` calls `shuttleengine.AgentConfinement` directly. It then sets `confinement.Env = launch.TentEnv`, so it never passes through the `tentConfinement` environment in `internal/shuttleengine/tentaccount.go`, which D1 names as the shim's channel.
   - So these sessions get D8's dropped grants (same `grants.yaml`, same `AgentConfinement`) but no shim dir on PATH and no `LYM_*` code-store variable.
   - They are operator launches, not reed strands, so they have no pane identity record. Even if they reached the broker, D6's placement would find no caller.
   - Result: every commit in a tented operator Claude session fails on the grant. The project body says `lym claude run` and `login` run tented too.
   - Fix: the record must decide this path. Either it gets the shim plus a broker placement it lacks today, or it is named out of scope with its loss stated.

2. **MEDIUM — D1: one shim directory per user, rewritten at every start, breaks across hubs and lym deploys.**
   - The directory sits under lym's per-user state dir, shared by every hub on the machine. Its script holds "the absolute lym binary path" of whichever start wrote it last.
   - Paths that rewrite or invalidate it:
     - another hub's start (its own lym build, or the gate's prebuilt binaries);
     - a landing's deploy, or the hardener's dev deploy, replacing or removing the binary.
   - A live session's `git`, reads included since every call execs lym, can then run a different lym version, or one with no `gitshim` verb, or one that is gone. That breaks all git in the session.
   - Revival (`reviveLine` in `internal/shuttleengine/tenter.go` → `tentConfinement`) rewrites the script but does not fix sessions already running.
   - Fix: the record should key the script per binary or per session, or bound how a running session is affected.

3. **LOW — D2: "lym's own git inside a tent … never reaches the shim" is too broad.**
   - Raw `exec.Command("git")` spawns exist outside gitexec's exec core: `internal/planglyph/delta.go` (quarry's delta, reached in-tent) and the test kits.
   - Inside gitexec, the version probe, the config listing and `hostgate.go`'s `remote get-url` are separate spawns that D2's resolution must also cover.
   - The outside spawns run reads, so they pass through the shim and still work, at one extra lym exec each. D2's claim should name them or be narrowed.

**Paths traced, by decision**

- **D1 shim on PATH**
  - Shuttle launch through `tentConfinement`: survives.
  - Revival and the restart on a switch change through `reviveLine` → `tentConfinement`: survive. The script is rewritten; the Claude env file from Prepare keeps the shim first.
  - Orch launch through the shuttle runner, compared by `orchengine/restart.go`: survives.
  - `lym claude run` and `login` through `claudecli/machine.go`: breaks (finding 1).
  - Cross-hub or deploy rewrite of the shared script: breaks (finding 2).
- **D2 real-git resolution**
  - gitexec core: survives once the plan covers its three separate spawns.
  - `planglyph/delta.go` and quarry: misread by D2's claim, but harmless (finding 3).
- **D3 routing variable**
  - `env.keep` keeps `LYM_*`, so tenter passes it through: survives.
  - Not set on the `lym claude run` path (finding 1).
- **D5/D6 broker placement**
  - Reed strands with identity records (task strands, orch): survive.
  - Operator `lym claude run`: no record, so it breaks (finding 1).
  - Host gitexec freeze while the caller's start is frozen: survives. The caller is blocked on the socket, and the daemon needs no shim.
- **D8 grants**
  - In-tent `lym gate test`, card-verify, the farm path (`pack-objects --stdout` only), loom decision, board and creel: survive, since they make no code-store write. My grep over driftcli, hardencli, verifytree, gatecli and gaterun found no worktree add, stash, commit or fetch.
  - In-tent `rm`, `mv`, `checkout --detach` and the `status` index refresh, which write only the admin dir: survive.
  - Pusher and Finalize run on the host: survive.
- **D9 start check**
  - `tentGuards` already reads each git checkout through `dotgit.Read`, and it runs at launch, revival and code-run confinement. Adding the probes there survives.
  - The `lym claude run` path calls `AgentConfinement` too. Whether its start check also runs `tentGuards` I did not confirm; if it does, an old policy refuses there as well, which is consistent.
- **D10 fabric refusals**
  - `fabriccli/fabric.go` already branches on `tenting.Inside()`, so a tent-mark refusal fits there: survives.

**Tool calls**

1. Grepped driftcli, hardencli, verifytree, gatecli and gaterun for code-store writes: whether code-run paths write git was not established before.
2. Grepped the callers of `tentConfinement`, `AgentConfinement` and `CodeRunConfinement`, and raw `exec.Command("git")` sites: to find launch paths that bypass D1's channel and spawns that bypass D2.
3. Read `claudecli/machine.go`'s launch and grepped orch's tenting: to see how `lym claude run` and the orch build their tent environment.
4. Read the `git_common_dir` placeholder source and `tentGuards`' git probes: to check that D3's and D9's state is read where the record assumes.
5. Read `reviveLine` and the `TentEnv` use in `claudecli`: to confirm revival goes through `tentConfinement` and `claude run` does not.
