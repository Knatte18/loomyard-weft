```yaml
lens: interactions
outcome: reported
```

Task: run the interactions lens over the decision record's pairs of decisions, its acceptance criteria and its constraints.

**Pairs checked**
- D2 × D9 (unread verdicts of `accept-held` and `blocking-escalate`): held.
- D2 × D8 (an `accept-held` override to `held` while `blocking-escalate` takes no override): broken, F1.
- D2 internal × D9 (the one `FullAutonomy` hook moves to `blocking-escalate` while `accept-held` goes to `orch` at `full`): broken, F2.
- D2 × D9 (the way forward circling's refusal gives when the level did not read): broken, F3.
- D4 × D5 (dobby reminders against "Slack gets only knock-offs and replies"): broken, F4.
- D3 × D5 ("a report line never goes to Slack" against posting the whole final text of a turn with an answer pending): broken, F5.
- D5 × D6 (a forwarded thread reply sets the pending answer, and the orch's reply posts): held.
- D5 × D10 (the role drops "open that turn's reply with it", and the hook stops keying on the marker): held.
- D7 × D8 and D7 × D10 (code rows resolve through `Decide`, text rows reach the orch through `lym beam autonomy`): held.
- D8 × D9 (overridable rows and the callers D9 names): held. Every overridable row that has a `Decide` caller (`accept-held`, `release-draft`) is read by a caller D9 names. The rows whose callers pass `read=true` with a level read elsewhere carry `lym`, `none` or `setting` cells, so they are closed to overrides.
- D8 × D9 unread (an unread level ignores overrides, and each row keeps its most restrictive verdict): held.
- D8 × D11 (per-cell source, refused display, re-render on a prime write, page shows the root only): held.
- D1 × D8 (only the operator sets the level; `set-autonomy` names `beam.autonomy_cells`): held.
- D2 × D4 (with `held-round-hold` unreachable at `full` without an override, a knock-off still holds only its own item): held.
- D10 × the PATTERN-autonomy-module constraint (same prompt at every level): held.
- D11 × D7 (`RenderActions` takes the enforcement field; the overview criterion): held.
- D12 × D2 and D12 × D3 (the glossary lines against the moved cells and the reporting rows): held.
- D8 × the PATTERN-config-layers constraint (the key is listed beside the per-task settings but is not one): held.
- D8 acceptance criterion × D8 (refusal of a `run_settings` value and of a local-layer value): held.
- D2/D9 acceptance criterion × D2's way forward: broken, F3.

**Findings**

F1 — BLOCKING, design. Location: `_lym/discussion/decision-record.md` D2 with D8.
Summary: an operator override `accept-held.halts: held` (or `full: held`) narrows only the orch's circling accept. The Bouncer's own refusal to accept over BLOCKING hangs on `blocking-escalate`, which D8 closes to overrides and which reads `none` at `halts`.
- At `halts`, the Bouncer's automatic accept still passes a round over an open BLOCKING finding once its budget is spent (`blockingEscalates` reads `false`). The operator's narrowing is bypassed by lym itself.
- At the hard cap, `awaitsOperator` does not mark the round as the operator's either. Circling accept is refused and continue is refused at the cap. `RoundHeld` reports held, but `held-round-hold` (`none` at `halts`, closed to overrides) never holds the run. The round is left with no way to pass and no hold, against D8's bound that an override only moves a cell between allowed verdicts.
- Evidence: `internal/shedadapters/bouncer.go:1626-1628` and `:1778-1780`; `internal/arbiterstop/heldround.go:23`; `internal/autonomyengine/held.go:145`; `internal/stopclass/actions.go:449-452`.

F2 — BLOCKING, design. Location: decision-record D2 (`blocking-escalate` wiring) with the `accept-held` move.
Summary: routing the one `FullAutonomy` hook to `blocking-escalate` (`lym` at `full`) also keeps `awaitsOperator` marking a hard-cap round with open BLOCKING as the operator's alone at `full`. `arbiterstop.AwaitsOperator` reads that mark without asking `accept-held`. So the arbiter path and the round's brief still send the round to the operator, while D2 gives the accept to the orch. The record does not say which behaviour wins.
- Evidence: `internal/shedadapters/bouncer.go:1771-1780`; `internal/arbiterstop/extraround.go:37-45`; `internal/arbiterstop/arbiterstop.go:233`; `internal/shedadapters/doc.go:186-189`.

F3 — MEDIUM, consistency. Location: decision-record D2 (the way forward in circling's refusal) with D9 and the D2/D9 acceptance criterion.
Summary: D2 says the refusal's way forward always names the `accept-held` override that set `held`. Under D9, `held` also comes from an unread level, where no override applies. A way forward naming an override is then false, and the criterion expects that same wording "when the level did not read".
- Evidence: the decision-record's D2, D9 and acceptance-criteria sections; `internal/loomcli/circling.go:97-107`.

F4 — BLOCKING, design. Location: decision-record D4 with D5.
Summary: D4 relies on the dobby's Slack reminders, but those lines open `<slug>: knock-off <key> open for N minutes` and `<slug>: waiting at <row>…`, with none of the four openers. If the relay enforces D5's two kinds, the reminders D4 keeps are dropped. If it does not, D5's narrowing is not enforced for any explicit post to `<shortname>:SLACK`.
- Evidence: `internal/dobbyengine/waitreminder.go:222` and `:247`; `internal/beamcli/dobbydeps.go:933-948`; `internal/slackengine/outbound.go:198-226`, which posts every routed mail with no opener check.

F5 — LOW, consistency. Location: decision-record D3 with the D5 bound.
Summary: D3 says a report line "never goes to Slack". D5 posts the whole final text of a turn that ends with an answer pending, and its bound admits that text "can hold status the turn also handled". A report line in that text then reaches Slack.
- Evidence: the decision-record's D3 and D5 Bound paragraphs.

Tool calls: none. No throwaway repository was created.
