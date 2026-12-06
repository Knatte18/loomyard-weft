---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Dropped the `(test)` mark instead of adding a tier0 enforcement test: no static scan can tell a post that reaches an orch through the reroute from one that bypasses it, and the routing is held by the tier1 `internal/orchroute` and `internal/dobbyengine` tests. The bullet is also narrowed to a run's item and names the down-or-stale fallback, which the self-check showed the proposed wording left false."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed replacement names the runner notifier as the hold notice, but that notifier is for a held turn end and sends nothing while a pause covers the run (internal/shuttleengine/hold.go notifyHeld), and `lym tender pause --hold` posts no notice (no creel post in internal/tendercli). D10 now says a hold the module places draws no notice to the orch."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Forwards carry the run tag and a notice's topic as proposed, but a question's forward carries no topic: creel's supersede returns an unread message under the same sender, holder and topic (internal/creelengine/verbs.go supersedeLocked), so a later notice would return a question's forward and leave the original with no forward."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report: discussion round 1

All changes are to `_lym/discussion/decision-record.md`.

## Changes

- **F1:** D3 now states that creel (new) counts a question an autonomy module's program holds as its asker's open question in `isOpenQuestion`, and so in `AwaitsReply` and `OpenQuestions`.
  That keeps the asker's turn-end hold through `creelcli.AwaitsReplyProbe` and the knock-off's view by the asker's slug.
  `isChaseable` is unchanged, so the chase runs on the module's `--expect-reply` forward, which the orch holds, and never on the original.
  The original settles on a relayed reply, the asker's removal, or the module settling it unanswered once the knock-off line for it reaches the module.
  The unverified `forward`-verb alternative was checked: `internal/creelengine/doc.go` says `forward` refuses a read message, so D3 says it does not serve.
  The Constraints fact is rewritten to the observed rule, and the tier1 `internal/autonomyengine` D4 bullet gains the hold and knock-off cases.
- **F2:** D3 gains a fifth condition: the module's tick record, written each tick through `lymdirs`, is younger than `autonomyengine.StaleAfter` (new).
  For posts the module already holds, `orchroute` records the fallback orch in a new `PostTags.Fallback`.
  The module marks each post it still tends each tick, and creel's sweep (new) moves an unmarked or stale-marked post to that orch, which takes it as at `off`.
  The `EnsureLive` sentence is replaced, citing `internal/orchcli/start.go` as its only production caller.
  The tier1 `internal/orchroute` bullet gains the stale-tick-record case.
- **F3:** D11 relays the answerer's answer as quoted data, under a module instruction naming it as the answerer's reading of the run's records that grants nothing the entry or record does not state.
  The answerer's launch carries a shell guard (new) and deny rules, with `PiecerSpec` named as carrying none and `Spec.DenyPublish` as the model.
  D4's relay quotes the orch's answer under an instruction naming the orch, and D4's Bound and Rationale now hold for the orch's and the answerer's text.
  The D11 review criterion checks the launch's denies.
- **F4:** fixed differently; see the frontmatter.
  The bullet reads: "Bringing a run's item autonomy covers to the orch at a level other than off: only the autonomy module, by the table's verdict, mails it, and with the module down or stale the orch takes it as at off; the orch's prompt is the same at every level."
- **F5:** D3's slug condition names its source: the sender's task slug for a strand sender, else `PostTags.Run`.
  `NotifyAsker` and `NotifyFrom` gain the run's slug, and the `internal/orchroute` bullet gains a hold notice and an absent pair's halt notice.
- **F6:** fixed differently; see the frontmatter.
- **F7:** D4 drops a reply to a gone asker, or one whose run has left this dobby, with one log line and a `lym-settle` event.
  It also settles the original unanswered if it is still open, and removes the record entry.
  An entry is removed once its reply is relayed or its original is settled.
- **F8:** fixed differently; see the frontmatter.
  D4 also says teardown drops only unread forwards.
- **F9:** D4 quotes a run notice without the `; autonomy: <level>` stamp and keeps a halt's `settle:` field.
  D5 and the `orch-role.md` review criterion say the orch acts on the module's instruction alone, and ignores a level stamp or `settle:` field in quoted data.
- **F10:** D1 states that the Orch and `RunNotices.Post` seams still return `ErrNoOrchStrand` when the orch has no recorded strand.
- **F11:** D8 names the row each step asks: the sweep asks `darn-from-note` or `motif-from-note`, the making asks `triage-agent-darn`, and the release asks `release-draft`.
  The texts of `darn-from-triage`, `darn-from-note` and `motif-from-note` now name hand-offs to the triage agent rather than "make and release".
  The stopclass acceptance bullet checks those texts.
- **F12:** the `PATTERN-autonomy-table` bullet now reads "Go asks it, and the overview renders it".
- **F13:** D3 gives the reason `full` is the most restrictive column for `autonomy-route`.
- **F14:** D8 drops a candidate that waits on the task directly or through other tasks, citing `internal/boardengine/layer.go`.
- **F15:** D6 reads landed from the run's status through `battenrecipe.LandOutcomeOf`, never from the board's `done` status.
- **F16:** the Open risks line is dropped, and Open risks reads `none`.
- **F17:** the stopclass acceptance bullet names tier0.

No test was added or changed, since the target is a decision record, so nothing was red-checked.

## Self-check

- fix-consistency 1, MEDIUM, PATTERN-autonomy-module false given D3's fallback paths: fixed. The bullet names the down-or-stale fallback and is narrowed to a run's item.
- fix-consistency 2, MEDIUM, Scope "In" omits the creel, orchcli and shuttleengine work: fixed. Two Scope "In" bullets were added.
- fix-consistency 3, MEDIUM, D10's hold notice to the orch contradicted "posts nothing more": fixed, merged with fix-claims 1.
- fix-claims 1, MEDIUM, D10 named the wrong source for the hold notice: fixed. D10 says a module-placed hold draws no notice, citing `internal/shuttleengine/hold.go`. Checked that `internal/tendercli` posts no notice on `pause --hold`.
- fix-claims 2, MEDIUM, the Constraints line misstated `AwaitsReply`: fixed. It now says `AwaitsReply` counts a question its strand asked only when `isOpenQuestion` does.
- fix-claims 3, LOW, teardown drops only unread forwards: fixed in D4.
- fix-proposal 1, MEDIUM, a taken question was stranded by a dead or stuck module: fixed, merged with fix-way-forward 2. The module marks each post it still tends each tick, and creel's sweep moves any post whose mark is stale, taken or not.
- fix-proposal 2, MEDIUM, a dropped reply left the original open: fixed. The module settles the original unanswered when it drops the reply.
- fix-proposal 3, LOW, topic supersede could return a question's forward: fixed. A question's forward carries no topic.
- fix-way-forward 1, MEDIUM, an unanswered forward left the original open until the run deadline: fixed. The module settles the original unanswered once the knock-off line for it reaches the module.
- fix-way-forward 2, MEDIUM, a stuck module stranded taken items: fixed, merged with fix-proposal 1.
- fix-way-forward 3, LOW, the acceptance clause named a knock-off the module test cannot drive: fixed. The clause asserts the original stays listed by `OpenQuestions` until the knock-off line reaches the module.
- fix-way-forward 4, LOW, D6 handed an unreadable-status note to the tidy agent: fixed. The hand-off is dropped, and the note stays.
- fix-way-forward 5, LOW, D8's release routing by origin had nothing to read: fixed. The release asks `release-draft` for every draft, and `darn-from-triage`'s text names the triaged-note hand-off.

## Disputed

None.

## Deferred

None.

## Rulings

None.
