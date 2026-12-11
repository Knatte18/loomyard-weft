```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I checked these as-proposed fixes: F1 (b), F2, F3 (option 1), F4 (a), F7, F8, F9 (second choice), F10, F11, F12, F13, F14, F15 and F16. Three findings.

1. **BLOCKING**. Changed text: D2's hard-cap bullet ("asks `accept-held` and marks the round only where `accept-held` reads `held`. … At `full` with no override the round therefore goes to the orch").
   - Summary: under F2's proposal the `hard-cap-extend` row's `lym` cell at `full` can never act, so lym's one extra round at the hard cap is lost silently.
   - Evidence: `ExtraRoundOpen` closes the round when `!facts.AwaitsOperator` (`internal/arbiterstop/extraround.go:27`). Its callers are `internal/shedarbiter/rulings.go:67` and `internal/loomcli/circling.go:368`.
   - Today `accept-held` reads `held` at `full` (`actions.go:232`), so the Bouncer marks the round and the extra round opens. After D2, `accept-held` reads `orch` at `full`, so no round is marked unless an override says `held`. The `hard-cap-extend` row still reads `none, none, lym`.
   - The record states no such change to `hard-cap-extend`. The D2 criterion ("not to be marked as the operator's alone") also pins exactly the case that closes the extra round.
   - The fix needs one of two things: `ExtraRoundOpen` gated on the hard cap and an open BLOCKING finding instead of on the mark, or a decision that `hard-cap-extend` at `full` acts only under a `held` override.

2. **LOW**. Changed text: D5, F1 option (b). The title now reads "Slack gets only knock-offs, their reminders and direct replies", and the reminder lines "still post".
   - Summary: the proposal leaves other text claiming Slack carries knock-offs and replies only.
   - Evidence: D5's row text, "post to Slack only knock-offs and the orch's replies to the operator's own Slack messages". D12's full autonomy line, "only a knock-off or a reply to the operator's own message reaches them, on Slack". Scope In, "to knock-offs and the orch's replies". The dobby's reminder lines now reach Slack too (`waitreminder.go:222,247`).

3. **LOW**. Changed text: D5's Reply bullet (F8). An answer is pending when a `read` event falls "after the last turn end the hook recorded".
   - Summary: the proposal says nothing about the case where no turn end is recorded yet: the first turn after this lands, a new orch strand, or a lost state directory.
   - Case: read literally, every `read` of relay mail still in creel's journal counts as pending, which can be up to 7 days of it (`journal.go:79`). The first turn end would then post its final text to Slack even though no answer is pending.
   - The record should say that a missing record reads as "now" and posts nothing.

Checked with no finding: F3 (option 1), F4 (a), F7, F9, F10, F11, F12, F13, F14, F15 and F16.

I created no throwaway repositories.

Tool calls:
- One grep for name validation on per-name config keys (to see whether `@` in a name is refused) and for the callers of `ExtraRoundOpen` and `HardCapExtend`. My context showed `extraround.go` but not its callers. The grep found no name validation.
