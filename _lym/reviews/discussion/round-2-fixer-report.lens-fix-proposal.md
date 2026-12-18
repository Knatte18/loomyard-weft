```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals the fixer carried out for F1–F4, looking for cases where they go wrong.

**Findings**

1. **MEDIUM.** Changed text: the D1 `TestCreelCLI` criterion in `## Acceptance criteria`, at "a reply to one delivered from a machine whose meeting is not linked is refused with the Slack readiness refusal".
   - The reply's refused case can still pass a gate that ignores which machine it is handed.
   - Evidence: the post's refused case says the record holds "a linked, mail-taking meeting for a machine other than the addressed one only". The reply's refused case does not say what else the record holds.
   - If that reply runs against a record holding only the not-linked meeting, a gate that opens on any linked, mail-taking meeting also refuses it. That is the review's F1 premise ("the reply half has no refused twin") carried into the new twin.
   - The case catches such a gate only if the record also holds, at the same moment, a linked, mail-taking meeting for another machine. An example is the machine whose reply is journaled.
   - The text should say so, as the post's twin does.

2. **LOW.** Changed text: D4, at "when it shows the link not linked or not taking mail, take the step D2 names for that meeting state", and the D4 review criterion's "D2's step for the meeting state when it is not".
   - D4's Bound says it changes only "the wording, and the two fields `lym peer list` gains". So the held or returned message's way forward in `internal/creelengine/machinemail.go` is fixed text, written when no meeting state has been read.
   - "The step D2 names for that meeting state" leaves open whether that text lists D2's steps for every state or reads the record at hold time. Reading the record would go past the Bound.
   - A reader of the message never sees D2. The decision should say the way forward lists D2's steps per state that `lym peer list` can show.

3. **LOW.** Changed text: D2's no-meeting bullet, at "and on `<machine>` for this machine", and the D2 criterion's matching wording.
   - With no meeting, this machine cannot read whether `<machine>` already approves it. So the step "`lym peer approve` … on `<machine>` for this machine" can be one already taken, which is the premise the review's F4 raised.
   - Evidence: `joinApprovals` (`internal/peercli/join.go:124-126`) asks for that approval whenever no approving meeting exists.
   - The bullet should word that half as conditional: "unless `<machine>` already approves this machine, which this machine cannot read without a meeting".

I checked the other proposals and they hold:
- **F2:** `not started` comes only from `record.PeerService` being false (`join.go:60-76`), and the verb refuses inside a tent (`join.go:30-33`).
- **F3:** `stillApproves` is checked only on a running link (`link.go:304`, `318`, `355`).
- **F4:** the one combined mail flag is at `link.go:172-173`.

No throwaway repository created.

Tool calls:
- One grep of `lymnet/farmserve/peerservice.go` and `lymnet/peerservice/discovery.go` for the `Mail` carrier, and of `cli_test.go` for `t.Parallel`. My context did not show where the peer service's mail carrier is set or whether `TestCreelCLI` rows run in parallel.
