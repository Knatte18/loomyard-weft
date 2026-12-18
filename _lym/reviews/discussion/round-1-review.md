---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:115
    summary: The D1 criterion for post and reply asks for creelengine rows on the creelfake bridge recording the machine it is asked about, a stand-in for creelcli's bridge that PATTERN-test-stand-ins forbids, and a mock of the module's own seam.
    fix: "In `## Acceptance criteria`, replace the fourth D1 bullet (post and reply hand the gate the receiving machine, creelengine rows with the `creelfake` bridge) with one row in `TestCreelCLI` in `internal/creelcli/cli_test.go`, tier 1. That test's daemon harness passes `r.bridge` into `creelengine.Options` (cli_test.go:424), so the row sets it to a real `slackBridge` whose geometry and beams seams point at a temp hub with no Slack token or setup and whose new meeting-record seam points at a record written with `peerservice.RecordMeeting` showing the receiving machine linked and mail-taking. The row asserts that the hub orch's post to `<machine>::ly:orch` is journaled where the same post with no such meeting is refused with the Slack readiness refusal. Add to `## Constraints` one line saying that `PATTERN-test-stand-ins` admits no new row on the `creelfake` bridge for this change, since the bridge creelengine is handed is creelcli's. Unverified: whether the harness can bring an inbound machine message for a reply row (it would need `DeliverMachine` called as the hub's PEER program); if it cannot, the criterion names the post row alone and says the reply's machine argument is covered by review. Unverified: that the row fails once `postMachine` hands the gate a wrong machine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:106
    summary: A meeting record left linked by a peer service that died is never cleared at restart and is rewritten only when that peer is met again, so the gate can stay open without limit; the Open risks line bounds each message by the hour but states no bound on the stale record, and D1's bound rests on it.
    fix: "Rewrite the `## Open risks` entry to state the observed fact with its pin: a meeting is rewritten only by `link` and `dropLink` in `lymnet/peerservice/link.go` (lines 153-191 and 221-234), and neither `Discovery.Run` (`lymnet/peerservice/discovery.go:156`) nor `RunPeerService` (`lymnet/farmserve/peerservice.go`) resets the record at start, so after a crash, OOM kill or power loss the record shows the link until the service meets that peer again, without limit when the peer stays off or this machine runs no discovery. State the consequence on a machine without Slack: every post to that machine passes the gate and comes back at its hour instead of being refused at the post. Then either record in D1's Bound that this is accepted, with the reason, or add a decision that bounds it inside the reader D3 introduces, leaving the peer service itself out of scope as Scope says. Unverified for the second choice: a liveness probe on the peer service's lock in the peers directory, `netdirs.PeerServiceLockName`, must not take the lock, because `RunPeerService` returns `ErrRunning` when another process holds it; this review read no non-acquiring probe in `lymnet/internal/filelock`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:65
    summary: D4's way forward tells the operator to check with lym peer list that the link is up, but lym peer list never reads the meeting record and prints a fixed link field, so the named check shows nothing about the link.
    fix: "In D4, either drop `lym peer list` and name a command whose output shows the meeting's linked and mail state, or add to D4 that `lym peer list` gains, per approved peer, the meeting record's `linked` and `mail` state read through `peerservice.ReadMeetings`, as `internal/peercli/join.go:50` already reads it, and add `internal/peercli/list.go` to `## Scope` In. Pin the fact in a Constraint: `runList` in `internal/peercli/list.go` lists peers from `peerengine.ReadRecord` with `\"link\": \"approved here\"` and calls no meeting reader. Update the D4 review criterion to the command chosen. Unverified: whether `lym peer join <machine>`'s output names the linked state; this review read only that it calls `ReadMeetings`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:68
    summary: A link-route message also comes back unsettled while the link stays up, when the receiving machine has no live hub of that shortname or its daemon does not run; D4's rationale assumes only a dropped link and its way forward gives a machine without Slack no step for that case.
    fix: "In D4, add to the way forward for `bridge-unsettled` a step for the receiving side, worded as an instruction the sender's operator can act on: ask the operator of the receiving machine to check that the hub whose shortname the address names is live there and its creel daemon runs. Rewrite D4's Rationale so it names both causes: the link dropped, and the link held while the receiving machine's `PeerMail.Deliver` gave no answer. Pin the second in a Constraint with its evidence: `PeerMail.Deliver` in `internal/creelcli/peermail.go` returns an error, so the link sends no answer and offers the letter again, for a daemon not reached or a shortname no live hub reads. Extend the D4 review criterion to that wording."
  - id: F5
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:47
    summary: D2's no-link refusals name lym peer approve as the way forward, but D1 also falls back to them for a machine already approved whose meeting is not linked, such as a peer that is off, or linked but not mail-taking, where that step is already taken.
    fix: "In D2, split the way forward by what the meeting record shows for the receiving machine: with no meeting or none approved, name `lym peer approve` as now; with a meeting that is approved but not linked, name the link check F3 settles; with a meeting linked but not taking mail, name that the other machine's peer service carries no mail, for example because it runs a lym without peer mail. Update the D2 criterion to name a row for each wording asked. Keep the Slack step in every case, as D2 says now."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:16
    summary: The closed list of wording D5 corrects misses the lym creel post help text, which says only an orch with its slack button on posts to another machine, and two daemon field comments that tie machine mail to the Slack bridge.
    fix: "Add to the `## Scope` wording bullet, to D5 and to the D5 review criterion: the post verb's help in `internal/creelcli/cli.go` (the sentence at lines 374-375, `only an orch with its slack button on posts to one`), which then says that the hub's or a beam's orch posts to one, over a link that carries mail to that machine without Slack, and otherwise with its slack button on; and the field comments of `Options.Bridge` in `internal/creelengine/server.go:54-55` and `bridge` in `internal/creelengine/pool.go:74-75`, which then say what D5 says of the daemon's machine bridge."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:85
    summary: The Constraint that the hub's Slack geometry builds file paths only is inexact; it also reads the hub's shortname from its Bolt record and the machine's name, though it reads no token or setup file.
    fix: "Reword the Constraint to: `hubgeom.SlackGeometry` reads the hub's shortname through `CreelGeometry` and the machine's name, and builds the Slack file paths, reading no token or setup file; it fails only when no per-user directory resolves (`internal/hubgeom/slackgeom.go`, `SlackMachine` and `SlackGeometry`), so it reads on a machine without Slack."
---

### [BLOCKING] D1's post and reply criterion asks for a stand-in of creelcli's bridge

**Location:** `_lym/discussion/decision-record.md:115`

**Issue:** The criterion asks for rows in the creelengine cross-machine tests "with the `creelfake` bridge recording the machine it was asked about".
`creelengine.MachineBridge` is filled in production by creelcli's `slackBridge` (`internal/creelcli/daemon.go:121`), so `creelfake.Bridge` (`internal/testkit/creelfake/bridge.go`) is a stand-in for another module.
`PATTERN-test-stand-ins` says an interface the module under test declares does not make its fake the module's own, and that a test that cannot drive the real module belongs in that module.
A row that records what the seam was asked also asserts calls into the repository's own code.
The support log's bound-breaker F1 already dropped a tier 1 assertion for this reason: it ran on the `creelfake` bridge and passed on the merge base.
The real bridge can be driven from creelcli: `TestCreelCLI`'s daemon harness passes its own `Bridge` into `creelengine.Run` (`internal/creelcli/cli_test.go:424`).

### [MEDIUM] A stale meeting record keeps the gate open without limit

**Location:** `_lym/discussion/decision-record.md:106`

**Issue:** Only `link` and `dropLink` write a meeting (`lymnet/peerservice/link.go:153-191`, `221-234`).
A graceful stop and the `ErrInstalled` restart reach `dropLink`, because `loop.stop` waits on `linkWork` (`discovery.go:379-387`).
After a SIGKILL, OOM kill or power loss, though, neither `Discovery.Run` nor `RunPeerService` resets the record.
It shows `Linked` and `Mail` until the service meets that peer again.
Each post is bounded by its hour, but the record states no bound on how long the gate keeps passing posts on that record.
D1's bound, "at the moment of the post", rests on it, and so does the claim that the bound is that hour.

### [MEDIUM] `lym peer list` shows no link state

**Location:** `_lym/discussion/decision-record.md:65`

**Issue:** `runList` (`internal/peercli/list.go:35-60`) builds each peer's row from `peerengine.ReadRecord` with the fixed `"link": "approved here"`.
It calls no meeting reader; in `peercli`, only `join.go:50` calls `peerservice.ReadMeetings`.
D4's way forward and its review criterion therefore name a check that cannot show whether the link is up.

### [MEDIUM] A message comes back unsettled while the link is up, and D4 offers no step

**Location:** `_lym/discussion/decision-record.md:68`

**Issue:** `PeerMail.Deliver` (`internal/creelcli/peermail.go:126-160`) returns an error for a daemon it cannot reach and for a shortname no live hub reads.
The link then sends no answer and offers the letter again each minute (`lymnet/peerservice/doc.go`, Mail).
The message comes back `bridge-unsettled` at its hour with the link up the whole time.
`machineHoldWayForward` (`internal/creelengine/machinemail.go:262-263`) words that reason as a Slack relay check.
D4 adds a link check that passes.
On a machine without Slack, neither step leads to the cause.

### [LOW] D2's no-link way forward names a step already taken

**Location:** `_lym/discussion/decision-record.md:47`

**Issue:** D1 falls back to the Slack readiness refusals for every case without a linked, mail-taking meeting.
That includes a peer that is approved but off: `dropLink` and `link` (`link.go:157-160`, `228-230`) record it unlinked.
It also includes a link that both sides approved but whose other side takes no mail: `Mail` needs `theirs.Mail` (`link.go:173`).
In both cases `lym peer approve` is a step already taken.

### [LOW] D5's closed list misses the post help and two daemon comments

**Location:** `_lym/discussion/decision-record.md:16`

**Issue:** The post verb's help at `internal/creelcli/cli.go:374-375` reads "only an orch with its slack button on posts to one".
That becomes false once D1 lands, and it is the place an operator reads first.
The comments at `internal/creelengine/server.go:55` and `internal/creelengine/pool.go:75` say a nil bridge means a daemon "without the Slack bridge", the wording D5 sets out to correct.

### [NIT] The geometry Constraint overstates what it skips

**Location:** `_lym/discussion/decision-record.md:85`

**Issue:** `SlackGeometry` (`internal/hubgeom/slackgeom.go`) first calls `SlackMachine`, then reads the shortname through `CreelGeometry`, then calls `SlackGeometryOf`.
"Builds file paths only" omits those reads.
The conclusion the Constraint draws holds.

## Rejected

- Bound-breaker's second path, a linked meeting recorded with `Approves: false` (`link.go:157-160`): it lasts only until the held link's next `stillApproves` check closes it and `dropLink` records the close, so it adds no bound beyond F2's.
- Walkthrough F2's proposed step, `lym peer list` for an approved peer whose link is down: it rests on the tool fact F3 shows false; F5 keeps the finding with a fix that depends on F3's answer.

Focus verdicts this round, not findings:

- D1's attack surface (focus 2): D1's Bound names what the link route skips, the slack button and the Slack setup, and the Rationale and Constraints name `lym peer approve` on both machines in place of `lym approve`.
  On a machine with Slack and the button off, a link-route post is carried by the link.
  The relay leaves it for its handover and then reports `button-off` (`bridgeout.go:160`, `248`), so nothing reaches Slack that the button would stop.
  The bound as stated names all of it; no defect.
- D1 end to end without Slack (focus 3): post, `PeerMail.Outbound`, delivery, settle and the hour return read no Slack state beyond `SendReady`; the machine hook only wakes the hour loop (`deliver.go:85`).
  Its gaps on return are F3 and F4.
- D3's placement (focus 6): `internal/creelcli/peermail.go` and `internal/slackengine/bridgeout.go` both import `lymnet/peerservice` already, so a reader there is reachable from both within `PATTERN-network-module`.
  The discussion stencil also bars gathering dependency lists, so leaving the place to the plan is no defect.
- The criteria against test economy (focus 7): the `TestSlackBridge` rows are rows in an existing table, and the sender row guards who may post across machines.
  The rows can point the bridge at a meeting record they wrote with `peerservice.RecordMeeting` once the bridge gains a meeting-record seam beside `geometry` and `beams`, as the relay's `bridgeSender.peerDirs` has; the tests build the bridge as a struct literal (`slackbridge_test.go:135`).
  The one criterion the rules do not admit is F1.
