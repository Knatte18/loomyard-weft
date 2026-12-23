# Card 4 — `lym peer join` opts the machine in and records its role

**Create:**
- `lymnet/peerengine/join.go`
- `plan:lymnet/peerengine#JoinRequest` -> `type JoinRequest struct`
- `plan:lymnet/peerengine#FarmFor` -> `type FarmFor struct`
- `plan:lymnet/peerengine#JoinResult` -> `type JoinResult struct`
- `plan:lymnet/peerengine#Join` -> `func Join(dirs Dirs, request JoinRequest) (JoinResult, error)`
- `plan:lymnet/peerengine#Record.Farms` -> `func (r Record) Farms() bool`
- `plan:lymnet/peerengine#Record.FarmsFor` -> `func (r Record) FarmsFor(peer string) bool`
- `plan:lymnet/farmserve#UserUnits.Restart` -> `func (u UserUnits) Restart(ctx context.Context, name string) error`
- `plan:lymnet/farmserve#UnitStarts.RestartPeerService` -> `func (s UnitStarts) RestartPeerService(ctx context.Context) (StartOutcome, error)`
- `plan:internal/peercli#joinRequest` -> `type joinRequest struct`
- `plan:internal/peercli#readyMachine` -> `func readyMachine(ctx context.Context, d deps, dirs peerengine.Dirs, sshPort string) (map[string]any, error)`
- `plan:internal/peercli#roleText` -> `func roleText(record peerengine.Record) string`

**Edit:**
- `lymnet/peerengine#Record`
- `lymnet/peerengine#Peer`
- `lymnet/peerengine/doc.go`
- `lymnet/farmserve/doc.go`
- `lymnet/testkit/farmkit#Systemd.Run`
- `lymnet/testkit/farmkit#systemdRecordings`
- `internal/peercli#newCommand`
- `internal/peercli#runJoin` -> `func runJoin(ctx context.Context, out io.Writer, d deps, request joinRequest) int`
- `internal/peercli#runStart`
- `internal/peercli#runList`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli/doc.go`
- `internal/peercli#newHarness`
- `internal/peercli#joinEnvelope`
- `internal/peercli#TestPeerJoin`
- `internal/peercli#TestPeerVerbs`
- `internal/shellguard#steerPeerGrantDeny`
- `internal/shellguard#peerGrantCommandPattern`
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard/doc.go`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `internal/creelcli#peerLinkStep`
- `internal/creelcli/doc.go`
- `internal/creelcli#TestSlackBridge`
- `internal/creelengine#peerLinkWayForward`
- `internal/creelengine/doc.go`
- `docs/gate-farm.md`
- `docs/overview.md`

**Delete:**
- `internal/peercli#joinLacks`
- `internal/peercli#joinApprovals`
- `internal/peercli#discoversHere`
- `internal/peercli#tokenFlowSentence`
- `internal/peercli#startHereLack`

**Intent:** D1 and D15: the operator's one verb opts a machine in, and today's groundwork verb of the same name goes.

`Record` gains `Joined`, `Send` and `FarmAll`; `Peer` gains `Farmed` and `TrustOrch`, set by `--farm-for` and `--trust-orch`.
The two peer members sit on the peer's entry, so they follow its key and go with it.
`Record.Farms` is true when the machine joined and `FarmAll` is set or an entry is `Farmed`; `FarmsFor` asks the same for one name.

`JoinRequest` holds pointers for the parts a flag names, so a part with no flag stays: `Send`, `FarmFor{All, Machines}` and `TrustOrch`.
It also holds `Slots`, `Capacity`, `OwnUser` and `FarmUser`.
`Join` does one update of the record:

- On a record not joined it drops every peer with its key files and its key line, parks the ports of a farm-user machine as a revoke does,
  and names the dropped machines in `JoinResult`.
  An earlier build's record has no `joined` member, so its approvals go here. Kept-off rows, mode and SSH port stay.
- It sets the named parts. `--farm-for` and `--trust-orch` replace their whole list, and `none` empties it.
  A name that no entry holds is refused, and nothing is recorded.
- It records `Slots`, else keeps the recorded pool, else `Capacity`, which the verb reads through `slotCapacity`.
- `OwnUser` sets the mode to own-user, on a machine of another or no mode.

The verb is `lym peer join` with no argument and the flags `--send`, `--farm-for`, `--slots`, `--trust-orch` and `--own-user`.
In order it:

1. Refuses under a strand, then with no terminal, each naming a terminal outside any lym session as the way forward.
2. Refuses `--slots` below 1 when the flag is given, and a name in either list that is not linked.
   No entry of a record that has not joined counts as linked, since the same join drops it.
   The refusal names `lym peer list`, and on a machine not joined the join without that list first and the join with it after.
3. In a WSL distribution with no farm user, no recorded mode and no `--own-user`, it writes the Windows script as `lym peer start` does,
   prints it as the lacking step, says to run the join again after it, and records no role.
4. Shows the role after the change, what each part grants, the names a list drops, the approvals an earlier build left that go, and the pool.
5. Takes one yes; any other answer changes nothing and says how to be asked again.
6. Records the join, then does all `lym peer start` does through `readyMachine`, which `runStart` shares.
7. Restarts a running peer service through its unit, at every join.
   So a join that failed after its record write is repaired by running it again, and no earlier build's process stays; links form anew within a round.
   For a service outside its unit it names `pkill -f 'lym farm peer-service'` and then `lym peer start`.

In this card the role is recorded and shown by the join and by `lym peer list`, and decides nothing yet.
`lym peer approve` still adds peers.
A reader finds the uses of the groundwork verb with ``grep -rn 'lym peer join' internal docs``:
`peerLinkStep` and `peerLinkWayForward` now name `lym peer list` for what a link lacks.

The guard's peer grant row matches `join` beside `approve`, `keep-off` and `serve on`, and its steer says that a verb which opts a machine in is refused.
The golden settings file carries the row's text and pattern, so its lines change with it.

Tests, `tier0`, under 0.6 seconds together:

- `TestPeerJoin` is rewritten around the new verb, and every row of the groundwork verb goes with the behaviour.
  Rows: a first join with no flag records a joined machine with no role and starts the peer service;
  no terminal and a strand are refused and leave the record as it was;
  a role change names one flag and keeps the rest; `--farm-for none` and `--send=false` drop a part;
  a name in `--trust-orch` that is not linked is refused;
  an answer of no changes nothing;
  a record of today's build with an approval, its key and its key line loses all three, and an unrelated key line stays;
  on such a record `--farm-for` with the approved name is refused before the yes;
  a WSL distribution with no farm user gets the script and no role.
- `TestRows_PatternsDenyAndAllow` gains `lym peer join`, `lym peer join --send` and a path-prefixed form as denied.
- `farmkit`'s systemd stand-in answers `restart` with a recording that names its source, as its other recordings do.

What it can let through: nothing yet, since no code reads the role. The bound of the verb is the terminal, the strand check and the guard row.

**ImpactSummary:** `lym peer join` changes meaning and its output shape; two creel messages and the guard row follow; no run decision changes.

**Commit:** 4: opt a machine in with lym peer join and record its role
