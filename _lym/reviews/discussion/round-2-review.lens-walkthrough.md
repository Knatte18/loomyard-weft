```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

Decisions walked:
- D1, a dead-driver run notice at `halts`, with the dobby's Orch seam handing the line to the module, which mails the orch: purpose met.
- D2, a beam's run posting `--parent`, resolved to `&lt;shortname&gt;:&lt;slug&gt;:AUTONOMY` through `FormatScopedProgram`: purpose met.
- D3, a rerouted `--expect-reply` question that the orch never answers, at `halts` and at `full` with the Slack button on: **not met**. The original never settles, so the asker's turn end is held with no end (F-W1).
- D3, a stuck module whose question was already forwarded, swept to the fallback orch: met, with the orch possibly answering twice (F-W3).
- D4, the orch replying to a forward, with the dobby restarting before the relay: purpose met, through the `internal/state` relay record.
- D5, a role render after the change, plus an older orch racing a release: purpose met.
- D6, a task that landed, then the done-run clear, then the module's next tick: **not met**. The run's status is gone, so the note stays (F-W2).
- D7, a tidy agent at `full` removing a note a landed commit covered: purpose met.
- D8, an upkeep note past `beam.triage_wait_h`, handed on a sweep line to the triage agent, which makes a draft that the module releases: purpose met.
- D9, a dead-code note filed `enhancement` and its run passing no red-first gate: purpose met.
- D10, a `settle: operator` halt at `full`, rerouted to the module, which holds the run while the dobby's own knock-off posts it: purpose met.
- D11, a question at `full`, an answerer started, its answer relayed quoted: purpose met.
- D12, the level dropped to `off` with an item in the mailbox, drained to the orch at the `off` verdict: purpose met.
- D13, glossary lines only: nothing to run.

Findings:

**F-W1 — BLOCKING, design, `_lym/discussion/decision-record.md:126-130` (D3, changed hunk)**
- Summary: D3 settles a rerouted question the orch never answers only "once the knock-off line for it reaches the module". At `halts`, and at `full` with the orch's Slack button on, no knock-off line ever reaches the Orch seam, so the original stays open and the asker's turn end is held with no end.
- Walk at `halts`:
  1. Creel chases the forward twice and settles it unanswered.
  2. The original, which the module holds, stays open under the new `isOpenQuestion`.
  3. The dobby's question stall sends one `[dobby chase]` line through `sendOrch`, which reaches the module.
  4. `lymActs(ActionKnockOff, halts)` is false, because the `knock-off` row reads `none` at `halts`, so no knock-off post or line ever follows.
  5. The module's settle trigger never fires.
  6. The module keeps marking the original each tick, so the fallback sweep never moves it either.
  7. `AwaitsReplyProbe` keeps holding the asker's turn end until the asker is removed.
- Walk at `full` with the button on: the knock-off goes to `seams.Slack`, and `OrchSentAt` is set without any `sendOrch`, so the line never reaches the Orch seam and the module never sees it.
- Evidence: `internal/dobbyengine/knockoff.go:613-635` (Slack post; the orch gets the line only while the button is off) and `:604-611` (the chase line through `sendOrch`); `internal/stopclass/actions.go:271-274` (`knock-off` reads `none` at `off` and `halts`).
- Fix: tie the module's settle of the original to an event that happens at every level the reroute covers. Examples are the forward being settled unanswered by creel's chases, or the dobby's question chase line reaching the module. State what the module then mails the orch.

**F-W2 — MEDIUM, design, `_lym/discussion/decision-record.md:233-234` (D6, changed hunk)**
- Summary: D6 reads "landed" from the run's own status through `LandOutcomeOf` and keeps a note "whose run's status no longer reads". But the dobby's done-run clear removes a done run's records soon after landing, so D6 prunes only in the few ticks between landing and the clear, and never prunes a note of a run cleared before the module saw it.
- Walk:
  1. Task X lands.
  2. Worktree-Teardown finishes.
  3. `clearDoneRuns` removes X's run directory once its pair is gone and its notice is posted.
  4. At the module's next tick at `full`, X's status does not read, so `Decision for X:` stays forever.
- The same holds for every note of a task that landed before the change, or while the level was below `full`. Those are the entry's own case ("removing a ruling note after its run landed").
- Evidence: `internal/dobbyengine/donerun.go:1-30` (clears a done run's records); `internal/battencli/cleanup.go:143-155` (`ClearDoneRun` removes the run directory); `internal/battenrecipe/land.go:32-42`.
- Fix: read "landed" from a source that outlives the clear, such as the run's tracked landing record or index row (which `PATTERN-run-records` lists as tracked), or the dobby's counted landings. Keep the rule that a board `done` status alone is not enough.
- Note: this round is incremental, so it may only be raised at BLOCKING. It sits on a changed hunk, but on its own I judge it MEDIUM.

**F-W3 — LOW, consistency, `_lym/discussion/decision-record.md:142-148` and `:183` (D3 sweep and D4 relay record)**
- Summary: when the fallback sweep moves an original the module already forwarded, the orch holds both the original and its forward. A reply to the forward that a recovered module later relays would answer an original the orch already answered directly.
- D4 removes a relay entry "once ... its original is settled", but its drop rule names only `asker-gone` and a run no longer under this dobby. It does not name an original that already holds a reply.
- Evidence: `_lym/discussion/decision-record.md:145-148` and `:181-185`.
- Fix: say that a moved original, or one that already holds a reply, drops its relay entry, and that the module withdraws or settles the forward.

Tool calls: none, and no throwaway repository was created.
