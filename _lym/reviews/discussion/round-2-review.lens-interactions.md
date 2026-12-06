```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I paired the record's decisions that touch the same state, then checked each acceptance criterion and constraint against them.

Pairs checked:
- D3 settle of the original × D1 hand-off of dobby lines × the knock-off at `full` with the Slack button on — **broken** (F-A)
- D3 settle of the original × D12 and the `knock-off` row at `halts` — **broken** (F-A)
- D3 per-tick mark and fallback move × D4 forward and relay record — **broken** (F-B)
- D11 answerer deadline × D1 question chase line × D3 knock-off bound — **broken** (F-C)
- D3 `isOpenQuestion` change × creel `sweepSubjects`/`releaseGoneHolder` (settled when the asker is removed) — held
- D3 reroute × D10 (`settle: operator` halt and arbiter hand-on reach the module; the hold draws no notice) — held
- D3 fallback for a stale module × D10 (halt goes to the orch as at `off`; the dobby's knock-off still posts) — held
- D4 quote without the stamp × D5 orch rule × D3 fallback (a raw stamped notice reaches the orch, which acts at `off`) — held
- D4 forward tags × creel supersede: `supersedeLocked` journals the older forward as undelivered and returns nothing to the module's mailbox, so no loop — held
- D4 run tag × pair teardown `DropRun` / asker-gone settle — held
- D2 scoped names × D3 choice of the run's own dobby — held
- D5 stale role file in an older orch × D8 release (status re-read, refused release dropped) — held
- D5 stale role file × D6 prune (a second remove of a note the old orch already removed has no rule; same shape D5 settles for D8) — held, a NIT at most
- D7 tidy removal × D8 bundling (dropped from its group) — held
- D7 tidy removal × D6 (D7's bound never touches ruling notes) — held
- D8 sweep × D9 (an `enhancement` dead-code note flows through the sweep; a `bug` type outside triage is a "type outside triage") — held
- D11 × D12 (verdict settled after a level drop goes to the orch) — held
- D12 × D3 (reroute stops at `off`; mailbox drained under `off` verdicts) — held
- D12 drop × D3 mark (the module keeps marking held posts while it drains) — held
- Constraint `PATTERN-autonomy-table` × D3, D12 (every level test goes through `Decide`) — held
- Acceptance tier1 `internal/autonomyengine` D3/D4 bullet × D3 at `halts` — **broken** (F-A: it pins a knock-off line that `halts` never produces)
- Acceptance tier1 `internal/orchroute` × D3 conditions (unread column `full`, live dobby, fresh tick record, program has read) — held
- PATTERN-autonomy-module text × D3 bound ("down or stale → orch at off") — held for a down module; F-A is a live, fresh module holding an item forever, which the text does not cover

Findings:

**F-A** — BLOCKING, design, `_lym/discussion/decision-record.md:126-130` (D3's settle of a rerouted question)
- Summary: D3 settles the original only "once the knock-off line for it reaches the module", but in two cases that line never reaches the module:
  - At `halts`, the `knock-off` row is `none`, so no knock-off exists.
  - At `full` with the orch's Slack button on, the knock-off goes only to the Slack seam and never to the Orch seam that D1 hands to the module.
- Effect: an unanswered forward leaves the original open forever, and the asker's turn end stays held. The live module marks the original every tick, so creel's fallback move never fires. The run stalls without reaching the operator.
- The tier1 acceptance bullet asserts the settle for a question "at `halts`", a path that cannot occur.
- Evidence:
  - `internal/stopclass/actions.go:271-274` (`knock-off` is `none` at `off` and `halts`)
  - `internal/dobbyengine/knockoff.go:614` (the post is gated by `lymActs(ActionKnockOff)`)
  - `internal/dobbyengine/knockoff.go:618-627` (the post goes to `seams.Slack`; with the button on, `OrchSentAt` is set and `sendOrch` is skipped)
  - decision-record.md:57-58 (D1 hands only the Orch and Post seams' lines to the module)
  - decision-record.md:144 (the module marks every post it has not settled)
  - decision-record.md:438-443 (the acceptance bullet)
- Fix direction: settle on an event every level and button state produces. Examples: the creel `unanswered` settle of the forward, or the dobby's `[dobby chase]` line for the question, which `sendOrch` sends at `halts` and `full`. Align the acceptance bullet with it.

**F-B** — MEDIUM, design, `_lym/discussion/decision-record.md:142-148` with `:178-185` (D3 fallback move × D4 relay)
- Summary: When the module stalls after it forwarded a question, creel's sweep also moves the original to the fallback orch strand. The orch then holds two copies: the forward and the original.
  - The orch's reply to the original goes straight to the asker.
  - Its reply to the forward waits in the module's mailbox.
  - A recovered module relays a second answer to the same original id.
- D4's drop rule names only an asker who is gone or a run no longer under this dobby. Whether "its original is settled" covers an original the orch already answered directly is left unstated.
- D3 also does not say whether the forward is withdrawn when the original moves.
- Evidence:
  - decision-record.md:147 ("The move covers a post the module has forwarded")
  - decision-record.md:183-185 (the drop conditions)
- Fix direction: on the move, the sweep withdraws the forward, or D4 drops a relay whose original is already replied.

**F-C** — MEDIUM, design, `_lym/discussion/decision-record.md:131` with D11 `:341` and D1 `:57`
- Summary: An answerer working on a question is not shielded from the dobby's question stall:
  - `readQuestionStalls` lists the original, since D3 makes it an open question.
  - After `beam.halt_chase_min` (default 10 minutes) a `[dobby chase]` line goes to the module through D1, and the module mails it to the orch through D4.
  - At `full`, the knock-off posts to Slack 10 minutes later.
- Both can happen while the answerer is still within `beam.answerer_timeout_min`, a deadline the record sets no relation to. The orch and the operator are then asked about a question the answerer is answering, and two answers can reach the asker.
- "Its deadline (D11) and the knock-off bound it" says both run, but not which goes first.
- Evidence:
  - `internal/dobbyengine/template.yaml:18` (`halt_chase_min: 10`, covering an agent's unanswered creel question)
  - `internal/dobbyengine/template.yaml:25` (the sibling cold agent's timeout is 20)
  - `internal/dobbyengine/knockoff.go:537-566`
  - decision-record.md:131, 341
- Fix direction: one of these:
  - the module drops a chase line for a question an answerer holds;
  - D11 bounds `beam.answerer_timeout_min` below `beam.halt_chase_min`;
  - the knock-off read skips a question the module has handed to an answerer.

Tool calls:
1. `internal/creelengine/verbs.go` `supersedeLocked` and `internal/dobbyengine/template.yaml` chase and timeout defaults: my context lacked how supersede disposes of a forward (to check for a loop back to the module) and the chase interval to compare with the answerer's deadline.

I created no throwaway repositories.
