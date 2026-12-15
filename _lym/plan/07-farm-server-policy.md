# Card 7 — farm-server-policy

**Create:**
- `plan:internal/farmserve#peerShare` -> `type peerShare struct`
- `plan:internal/farmserve#connection.admit` -> `func (c *connection) admit() (peerShare, string)`
- `plan:internal/farmserve#connection.queueReport` -> `func (c *connection) queueReport() farmwire.QueueReport`
- `plan:internal/farmserve#pairingKey` -> `func pairingKey(pairing farmwire.Pairing) string`
- `plan:internal/farmserve#answerLog.askAs` -> `func (l *answerLog) askAs(s *scheduler, share peerShare, runID uint32, slots int)`
- `plan:internal/testkit/farmkit#Peer` -> `const Peer = "peer"`
- `plan:internal/testkit/farmkit#Origin` -> `const Origin = "https://example.invalid/hub.git"`
- `plan:internal/testkit/farmkit#PolicyFile` -> `func PolicyFile(t testing.TB, policy peerengine.Policy) string`
- `plan:internal/testkit/farmkit#WritePolicy` -> `func WritePolicy(t testing.TB, path string, policy peerengine.Policy)`

**Edit:**
- `internal/farmserve#Options`
- `internal/farmserve#checkServable`
- `internal/farmserve#storePairing`
- `internal/farmserve#loadPairings`
- `internal/farmserve#pairingsDir`
- `internal/farmserve#server.startLocked`
- `internal/farmserve#server.join`
- `internal/farmserve#dialer`
- `internal/farmserve#newDialer`
- `internal/farmserve#lease`
- `internal/farmserve#scheduler.request` -> `func (s *scheduler) request(caller string, share peerShare, request farmwire.LeaseRequest, answer func(farmwire.LeaseAnswer))`
- `internal/farmserve#scheduler.grantHeads`
- `internal/farmserve#scheduler.measure`
- `internal/farmserve#scheduler.report`
- `internal/farmserve#newTreeStore`
- `internal/farmserve#newBuildStore`
- `internal/farmserve#treeStoreItems`
- `internal/farmserve#buildStoreItems`
- `internal/farmserve#TestBuildStoreKeepsALaterRunsTree`
- `internal/farmserve#TestTrimRemovesEveryKindOfItem`
- `internal/farmserve#TestTreeStoreChecksOutAndListsHeldTrees`
- `internal/gatecli#farmRig.seeTheWorktree`
- `internal/farmserve#dialer.serveRuns`
- `internal/farmserve#connection.requestLease`
- `internal/farmserve#connection.queueLease`
- `internal/farmserve#connection.answerLease`
- `internal/farmserve/doc.go`
- `cmd/lym#farmServeOptions`
- `internal/testkit/farmkit#Pairing`
- `internal/testkit/farmkit#ProbeFlags`
- `internal/farmserve#TestScheduler`
- `internal/farmserve#answerLog`
- `internal/farmserve#answerLog.ask`
- `internal/farmserve#TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`
- `internal/farmserve#newLeasedSession`
- `internal/farmserve#TestAnUpdateThatArrivesBrokenIsGivenUp`
- `internal/farmserve#leasedSession.checkCleanedUp`
- `internal/farmserve_test#pairingJSON`
- `internal/farmserve_test#options`
- `internal/farmserve_test#TestRun`
- `internal/farmserve#startSecond`
- `internal/farmserve#handPairing`
- `internal/gatecli#newStartScriptRig`
- `internal/gatecli#TestStartScript`

**Uses:**
- `plan:internal/peerengine#ReadPolicy`
- `plan:internal/peerengine#Policy.Accepts`
- `plan:internal/farmcore#Admit`
- `plan:internal/lymdirs#FarmPolicyDir`
- `plan:internal/lymdirs#FarmPolicyFileName`

**After:**
- `1-peer-record-and-policy`
- `5-farmwire-peer-fields`
- `6-farmcore-peer-choice`

**Intent:**
D4 on the serving side.

Policy file: `Options` gains `PolicyFile`, the file the server rereads at every lease through `peerengine.ReadPolicy`; an empty path, as a hand-built `Options` holds, reads as no file and approves no peer.
`Options` also gains `PolicyRecheck`, how often a connection rereads the policy to report a change, 5 seconds when zero; tests shorten it.
`cmd/lym#farmServeOptions` sets `PolicyFile` to `lymdirs.FarmPolicyDir`/`lymdirs.FarmPolicyFileName` and takes a test flag `-test-policy <file>` that replaces it, and `-test-policy-recheck <duration>` that sets `PolicyRecheck`; serve and probe modes share the parse, so the probe mode accepts both flags too, and a later `-test-policy` on a command line wins over an earlier one.
`-test-policy` skips the operator's policy file, so every admission rule of D4 then rests on a file the caller wrote.
The flags bound themselves: `farmServeOptions` honours `-test-policy` and `-test-policy-recheck` only when `-test-root` is also given, which sets the other test-only paths too;
without `-test-root`, `PolicyFile` stays `lymdirs.FarmPolicyDir`/`lymdirs.FarmPolicyFileName` and both flags are ignored.
That bound matters because the sender writes the server's argv in its start program and the farm user's key has no forced command until peer-ssh-entry-link builds one, so a farm-user login could otherwise restart the server on a policy it wrote.
Every `farmkit.ProbeFlags` caller passes `-test-root` (`farmkit.ConnectFarm`, and each hand-built argv in `internal/farmserve`, `internal/farmlisten` and `internal/gatecli`), so the appended `-test-policy` takes effect there.
On a farm-user machine the server reads only that file, never the operator's D1 record; peer-own-user-runner points an own-user server at the record.

Pairings: `checkServable` refuses a new pairing with an empty or non-plain `Peer` (the same base-name rule as `Hub`) or an empty `Origin`, naming the two approvals, run by the operator as `lym peer approve` on each machine, and `lym gate farm pair` from a lym of this build as the way forward.
`gatecli` sends no peer or origin until card 9, so cards 7 to 9 land in one batch (the overview's Shared Decisions); card 7 alone would refuse every pairing `gatecli` sends.
`pairingKey` is `<peer>/<hub>`: `storePairing` writes the pairing as `<hub>.json` in a directory per peer under `pairingsDir`, and `newDialer`, `server.startLocked` and `server.join` key the dialer by it.
The dialer keeps the key, and `dialer.serveRuns` names the scheduler's caller `<key>#<n>` in place of `<hub>#<n>`, so two peers' pairings of hubs that share a short name never meet in the scheduler; the tree and build stores take the key's two names as nested directories for the same reason.
`newTreeStore` and `newBuildStore` take the key and lay a store out at `<peer>/<hub>`, and `treeStoreItems` and `buildStoreItems` walk the `<peer>/<hub>` level, so each hub store and each kept build stays one trim item and a trim never removes a peer's every hub store.
No step migrates a `<hub>` store an earlier build left on a tmpfs the machine keeps; the server makes its own stores at `<peer>/<hub>`, and the old entries age out through the trim.
The store-layout tests follow the nesting: `TestBuildStoreKeepsALaterRunsTree`, `TestTrimRemovesEveryKindOfItem` and `TestTreeStoreChecksOutAndListsHeldTrees` read the stores at `<peer>/<hub>`, and `farmRig.seeTheWorktree` globs `trees/*/*/` where it globs `trees/*/` today.
Both names are plain base names, so no two pairings share a key.
`pairings.go`'s file header becomes: keeps the server's stored pairings, one file per peer and hub.
`loadPairings` reads `*/*.json`; every pairing file directly under `pairingsDir`, as an earlier build stored them with no peer and no origin, is removed and warned about, naming the peer setup script and the two approvals as the way forward.
It runs at every start, a `-swapped` start included, since `serveHeld` calls it on both paths.
A pairing whose peer the policy does not approve is still dialled, so its listener gets the refusal cause, but it is granted no lease.

Admission: `connection.admit` reads the policy and returns, through `farmcore.Admit` with the pairing's peer and origin, the peer's share (name and slot cap) or a refusal that names this machine, the cause and its way forward, each step the operator's from a shell outside any lym session:
serving off names `lym peer serve on` on this machine;
an unapproved peer names `lym peer offer <this machine>` on the peer, then `lym peer approve <peer> --offer <token>` here, and the peer setup script;
an unaccepted origin names `lym peer approve <peer> --hubs <every accepted origin and this one> --slots <the peer's cap>`, so following it keeps the peer's other hubs and cap.
`connection.requestLease` answers a refused lease at once with that refusal, as it does for a mismatch; `queueLease` passes the share to `scheduler.request`.
`connection.answerLease` admits a grant again before it answers it: a request queued before a revoke or `serve off` and granted after is released and answered with the refusal, so no new lease starts after either.
A lease already granted keeps its grant, so a run already started finishes.
In this part `pairing.Peer` is the sender's own claim: any key the farm user's `authorized_keys` holds can name another approved peer and take that peer's hubs and cap.
The bound is D4's forced command that names the peer on its login (D5), which peer-ssh-entry-link builds; until then the policy limits only senders that name themselves truthfully.

Caps: `lease` gains the share; `scheduler.request` clips the slots asked for to the peer's cap; `grantHeads` grants the first queued request whose peer's granted slots plus its own stay within the cap and whose slots fit, so a peer at its cap waits without blocking another peer's request, inside the machine's slot count.
`measure` picks the same request: the first queued request whose peer stays within its cap, and weighs the root for it when its slots fit, so `grant` never loops on a reading `measure` did not take.
The cap is the only new reason to skip a request: an eligible request whose slots do not fit the free slots still blocks every request behind it, as the head does today.
A zero share, as tests that pass `peerShare{}` hold, has no cap.

Queue report: `dialer.serveRuns` sends `connection.queueReport` in place of the scheduler's report: the scheduler's report reduced to this connection's peer.
`scheduler.report` takes the peer name, since only the scheduler's holders and queue carry the caller key, which the wire entries lack:
it keeps the `Holders` and `Queued` entries of callers whose key starts with `<peer>/`, so no other peer's worktree path or tier is sent, and sets `Slots` to the farm's slots less the slots other peers' holders hold.
`connection.queueReport` caps that `Slots` at the peer's cap and sets `Refusal` to the admission refusal, empty when admitted.
`scheduler.report` with an empty peer returns the whole farm unfiltered: the farm's slots with no subtraction, every holder and queued request, and the `Hold`, as a zero `peerShare` has no cap.
`Hold` is reported whatever the peer.
Production passes the connection's peer, never empty, because `checkServable` refuses an empty `Peer`.
Every existing call passes an empty peer and keeps its assertion unchanged:
the report calls inside `TestScheduler` (`TheReportListsHoldersAndQueuedRequests` holds its run under the caller key `hub`),
`TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied` (caller key from `connectionOn`),
`TestAnUpdateThatArrivesBrokenIsGivenUp` and `leasedSession.checkCleanedUp`.
The peer's `auto` chooser, which counts both lists against `Slots`, then weighs the slots this peer can take now.
`serveRuns` sends the first queue report before it answers any lease, so a chooser never weighs the Hello's whole pool for a peer;
`offersSlots` keeps comparing the Hello's farm-wide count, since it judges whether the farm's server must restart with more slots, not what this peer may take.
Its report loop wakes on a scheduler change as today and also every `PolicyRecheck`, sending a report on that wake only when the refusal or the reported slots changed since the last report sent.
So a refusal the operator lifts, or one a `serve off` or revoke raises while the farm sits idle, reaches the listener within one recheck, and the sender's early stop (card 9) never holds a stale refusal.
The recheck is a bounded wait of at least a second, as `PATTERN-daemon-wakeups` asks.
`doc.go` describes the policy file and its recheck, the peer and origin a pairing names, the per-peer pairing directories, the start's drop of an earlier build's pairing and the per-peer cap.

Tests and kit: `farmkit` gains `Peer` and `Origin`; `farmkit.Pairing` names them.
`PolicyFile` writes a policy to a file of the test's own and returns its path; `WritePolicy` rewrites a policy file in place, which a running server reads at its next lease and recheck.
`ProbeFlags` appends `-test-policy` naming a `PolicyFile` of a policy approving `Peer` for `Origin` with a cap of 64, so every server a test starts with the kit's pairing and flags is admitted as today.
Hand-built pairings name `farmkit.Peer` and `farmkit.Origin` too: `pairingJSON`, `startSecond`, `handPairing`, `newStartScriptRig` and the two in `TestStartScript`; `options` sets `PolicyFile` to an approving file in the test's directory.
`answerLog.askAs` names the scheduler caller `<share's peer name>/hub`, so the report's `<peer>/` filter matches the runs it holds.
`TestScheduler` gains a row through the new `answerLog.askAs`: a peer with cap 1 on a two-slot farm is granted one run, its second request waits while another peer's request behind it is granted, and its release grants the waiting one; on a two-slot farm, `scheduler.report` for peer A with peer B holding one slot shows one free slot and no holder of B.
`answerLog.ask`, `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied` and `newLeasedSession` pass `peerShare{}`.
`TestRun`'s subtests that open a stored pairing at `<pairings>/hub.json` open it at `<pairings>/peer/hub.json`, and every other check of those subtests holds unchanged under the per-peer directory.
`TestRun` gains rows: a pairing file of an earlier build directly in the pairings directory is gone after a start while a stored pairing naming peer and origin is served; a new pairing whose peer is `..` is refused naming the field.
The tier0 rows add about 1 second to one tier0 run; card 10's tier1 test drives admission, refusal, recheck and cap end to end, and reads the drop's log line from the server's stderr.

**ImpactSummary:** every farm server start and lease now passes the policy; production callers are cmd/lym's serve and probe modes, and every test that starts a server goes through farmkit or the listed hand-built pairings.
