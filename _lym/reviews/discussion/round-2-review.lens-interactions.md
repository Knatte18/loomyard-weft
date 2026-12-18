```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions, and each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D3 (gate and relay share one meeting reader, and each keeps its own answer to an unreadable record): held.
- D1 × D2 (refusals on the Slack route when no link exists; the non-orch refusal applies on both routes): held.
- D1 × D4, the returned message: held. D1's Bound sends a link-route post back with D4's way forward, and D4 covers the unsettled and `button-off` returns.
- D1 × D4, the lock probe: broken. D1 rejects probing the peer service's lock, but D4's first step runs a verb that takes that lock (F-I1).
- D2 × D4 (both name link steps for the same meeting states): broken. D4 names no step when `lym peer list` shows the link not linked or not taking mail, though D2 has one for each state (F-I2).
- D3 × D4 (`lym peer list` prints the raw `linked` and `mail` fields through `ReadMeetings` and does not copy D3's rule): held.
- D1 × D5 (help, the Across machines rule and the field comments against the gate D1 sets): held.
- D2 × D5 (the non-orch refusal names no slack button, and D5's wording matches): held.
- D2 × Constraint `PATTERN-refusal-way-forward` (every way forward is a step its receiver can take): broken (F-I3).
- D1 × Constraint fallback (relay reports `button-off` and holds `peer-unapproved`): held.
- D1 × Constraint tented budget: held.
- D1 × Constraint stand-ins, and the TestCreelCLI criterion: held, since the rig already passes `r.bridge` (`cli_test.go:424`).
- First D1 criterion × D1 Bound: held.
- Second and fourth D1 criteria × D1 Bound ("only for a machine the record shows linked"): broken (F-I4).
- D2, D3 and D4 criteria × their decisions: held.

**Findings**

- **F-I1** — LOW, consistency, `_lym/discussion/decision-record.md:51`
  - D1's Bound rejects a liveness probe because it would take the peer service's lock and make a starting service return `ErrRunning`.
  - D4 (line 84) sends the operator to `lym peer join &lt;machine&gt;` to check that the service runs. That verb calls `UnitStarts.PeerService`, which takes the same lock with `filelock.TryAcquire` when the unit is loaded but inactive.
  - Where no unit can be used, that verb starts a new peer service instead and reports `started`, never `running`, so it cannot tell whether a service already runs.
  - Evidence: `internal/peercli/join.go:61-73`, `lymnet/farmserve/unitstarts.go:107-131`.

- **F-I2** — MEDIUM, design, `_lym/discussion/decision-record.md:85`
  - D4 says to check with `lym peer list` that the link is linked and takes mail, and gives a next step only for "when it is".
  - When the list shows the link not linked or not taking mail, D4 names no step. This is the dropped-link cause its own Rationale names.
  - D2 (lines 60-66) already has a step for each of those meeting states, and D4 does not point to them.
  - Evidence: `lymnet/peerservice/link.go:221-234`, where `dropLink` records `Linked` false.

- **F-I3** — MEDIUM, design, `_lym/discussion/decision-record.md:62`
  - D2's refusals go to the posting orch and tell it to run `lym peer approve &lt;machine&gt;` here.
  - Line 60 has the same problem: it names "`lym peer approve` on both machines" without saying the operator runs it.
  - The shellguard peer-grant row refuses `lym peer approve` for every run, the orch included. So the Constraint at line 130, that every refusal names its way forward, gives the orch a step it is denied.
  - `lym peer join` already words this as "the operator runs `lym peer approve …` at a terminal on …".
  - Evidence: `internal/shellguard/rows.go:396-414` and `825-832`, `internal/peercli/join.go:122,125`.

- **F-I4** — MEDIUM, consistency, `_lym/discussion/decision-record.md:152`
  - Line 150 tests "no meeting for the machine" and line 152 tests "the same post with no such meeting". Both can be met by an empty record.
  - With an empty record, a gate that opens whenever any meeting is linked and mail-taking, ignoring the machine it is handed, passes every row. That breaks D1's Bound "only for a machine the meeting record shows linked".
  - The reply row has no negative counterpart at all.
  - Fix: make each negative row keep a linked, mail-taking meeting for another machine.
  - Evidence: `lymnet/peerservice/meeting.go:53-60`, where `RecordMeeting` keeps one meeting per machine, so a record holding two machines is buildable with the real writer.

Tool calls:
1. grep of `decision-record.md` for the line numbers of the cited sentences; the inherited copy of the record carried no line numbers.

No throwaway repository was created.
