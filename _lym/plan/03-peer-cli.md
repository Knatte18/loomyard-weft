# Card 3 — peer-cli

**Create:**
- `internal/peercli/doc.go`
- `plan:internal/peercli#Command` -> `func Command() *cobra.Command`
- `plan:internal/peercli#deps` -> `type deps struct`
- `plan:internal/peercli#TestPeerVerbs` -> `func TestPeerVerbs(t *testing.T)`

**Extends:**
- `cmd/lym#newRoot`
- `pattern/PATTERN-cli-cobra.md`
- `docs/overview.md`

**Uses:**
- `plan:internal/peerengine#MakeOffer`
- `plan:internal/peerengine#Approve`
- `plan:internal/peerengine#Revoke`
- `plan:internal/peerengine#SetServing`
- `plan:internal/peerengine#ReadRecord`
- `plan:internal/peerengine#UserDirs`
- `plan:internal/gateslot#FarmPeersKey`
- `internal/gateslot#LoadConfig`

**After:**
- `1-peer-record-and-policy`
- `2-farm-peers-key`

**Intent:**
A new CLI module `internal/peercli` exposes `Command()`, the `lym peer` cobra subtree (`PATTERN-cli-cobra`), mounted in `cmd/lym#newRoot`'s `root.AddCommand` list so `cmd/lym/registration_test.go` and the `newRoot` walk in `cmd/lym/clitree_test.go` cover it.
Every command has a lower-case `Short`, every leaf the operator `audience` annotation, and every `RunE` checks `clihelp.ShouldAbort` first; output goes through `internal/output`.
`peercli` imports `peerengine`; the verbs hold no record logic of their own.
Beside `peerengine` it calls `gateslot`, `machinename`, `tenting`, `agentname`, `lymcwd` and `lymdirs`, so `pattern/PATTERN-cli-cobra.md`'s Package naming list gains a `peercli` line beside `machinecli`'s, and `docs/overview.md`'s package tree gains `internal/peerengine/` and `internal/peercli/` lines.

Leaves, each a thin call into `peerengine` through `deps` (the `peerengine.Dirs`, this machine's name from `machinename.Name`, whether the farm user `lymdirs.FarmUserName` exists on this machine, `inTent` set to `tenting.Inside`, the environment's `agentname.StrandNameEnv` value, and `hubFarm`, which returns the `gate.farm.peers` and `gate.farm.ssh` of the hub holding the working directory through `lymcwd` and `gateslot.LoadConfig`, and reports no hub outside one):
- `offer <machine> [--ssh <destination>]` prints the token. The mode it names is own-user when the record says so, farm-user when the farm user exists, and none otherwise. On a farm-user machine it refuses a `--ssh` destination that logs in as any user but the farm user, naming `--ssh ssh://lymfarm@<host>:<port>` as the way forward, since a sender matches `gate.farm.ssh` by user (D3).
- `approve <machine> [--offer <token>] [--hubs <origin>,…] [--slots <n>]` records the peer; `--slots` defaults to 1, and one below 1 is refused naming `--slots 1` or more as the way forward.
- `revoke <machine>` removes the peer; no lease to or from it starts after, and a run already started finishes. On a farm-user machine its output says the peer's key stays in the farm user's `authorized_keys` until the operator reruns the peer setup script, and the forced command refuses the peer from now on. Removing an own-user forced-command line is peer-ssh-entry-link's. A machine the record does not hold is refused, naming `lym peer list` as the way forward.
- `list` names each peer, its SSH destination, its accepted hubs and slots, and its link state: approved here, or revoked with its key kept until the peer setup script reruns.
  Run inside a hub, it also names every entry of `gate.farm.peers` that no record entry approves, and a `gate.farm.ssh` that no approved entry matches by user, host and port, each with the way forward: the operator's lym on that machine trusting the release key through `lym machine release trust`, `lym peer offer` and `lym peer approve` on both machines, and a run of that machine's peer setup script. Outside a hub it lists the peers alone.
- `serve on [--own-user]` and `serve off`, under a `serve` group that is not invocable itself. `serve off` stops new leases from every peer while running ones finish; `--own-user` records the mode, and peer-own-user-runner starts the server on it.

The farm-user fact in `deps` feeds `Approve`, `Revoke` and `SetServing` alike.
A verb whose policy rewrite reports `PolicyAwaitsSetup` says the change is in the record alone and names a run of the peer setup script as the way forward;
`PolicyNone`, a machine that only sends runs, names no setup script.
`approve` and `serve on` grant, so they refuse inside a tent, as `lym machine release trust` does, and in a process whose `LYM_STRAND_NAME` is set; each refusal names running the verb from a shell outside any lym session as the way forward.
That is the bound on the new verbs: on a tented machine an agent cannot grant; on an untented one the strand check and card 4's shell guard rows stop the plain forms, and an agent that clears its strand name and passes the guard still can, as D1's Bound states.
`offer`, `list`, `revoke` and `serve off` grant nothing and refuse neither.
Every refusal names its way forward (`PATTERN-refusal-way-forward`).

`TestPeerVerbs`, tier0, drives the verbs' run functions with `deps` over temporary directories, one row per verb outcome a criterion needs:
an `approve` and a `serve on` with `LYM_STRAND_NAME` set, and each with `inTent` true, are refused, naming the shell outside any lym session, and leave the record unchanged;
`offer` then `approve` round-trips and `list` names the peer approved; `revoke` then `list` no longer names it and, as a farm-user machine, prints the authorized-keys line;
`serve off` writes `serving_off` to the policy file; `list` with a `hubFarm` stub naming an unapproved machine in `gate.farm.peers` and a `gate.farm.ssh` no entry matches names both with the way forward;
`offer` on a farm-user machine with a `--ssh` of another user is refused naming the farm user.
It adds about 1 second to one tier0 run.

**ImpactSummary:** a new CLI package mounted once in `newRoot`; the two doc and pattern files only gain lines, and no existing caller changes.
