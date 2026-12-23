```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round 1 fix change set against its siblings and the findings' sets.

Sets left unchecked: none for the sets F1, F3, F6, F7, F9, F10, F12 and F13. Not re-searched with a call of their own: F2, F4 and F5 (no set premise), F11 (covered by the F12 search and the help text in context) and F14 (one site).

Findings:

1. LOW. F12 (lists of causes that judged no code): three sibling lists still leave out the farm fault.
   - `internal/websterengine/verifygate.go:232`: "A run judged no code when its result is a crash, a pressure stop, a config refusal or a lost prebuilt binary".
   - `internal/landingshed/prreview.go:729`: "A runner crash, a memory pressure stop, a gate config refusal or a lost prebuilt binary judges no code."
   - `internal/landingshed/doc.go:177`: "A gate judged no code when its result is a crash, a pressure stop, a config refusal or a lost prebuilt binary".
   - `internal/landingshed/verifygate.go:334` and `:517`, `loomshed/verifygate.go`, `weaverengine/verify.go` and `webstercli/verify.go` now name it, so these three disagree with them.

2. LOW. F12, same set: `internal/landingshed/doc.go:226-227` lists the transient halt kinds as "budget-only failures, a memory pressure stop, a lost prebuilt binary and a batch gate that failed with no failed run". A farm fault now halts as `no-failing-run` on the landing gate too, not only on a batch gate (`_lym/landing/summary.md:27`, `docs/gate-farm.md:782`). This one is weaker than finding 1: I did not check the code path for how a non-batch farm fault is classed.

3. LOW. F6: the fix stopped `farmattempt.go` claiming that the farm dropped the entries, because a drop can fail, but two twins of the claim stand.
   - `lymnet/farmwire/runmessages.go:243`: "The farm has dropped the damaged entries, so the next run builds the file anew."
   - `internal/gatecli/farmdoc.go:379`: "The farm drops the damaged entries before the attempt ends."
   - `cachefault.go` `mendCaches` still only logs a failed drop.

Checked and in agreement: the budget re-run texts (`farmroute.go:313-316` already carries the pinned exception), no "runs again on this machine" wording left for the JUnit size case, both texts giving the tmux-tier refusal reason, the `_cgo_` pattern's docs, and the guard-step early peer check (no doc says a guard step is skipped).

Calls (none created a throwaway repository):
1. Grep for local-rerun wording (F9, F10, F13): sibling docs were not in context.
2. Grep for prebuilt, crash and pressure cause lists (F11, F12): files outside the diff were not in context.
3. Grep for farm fault and damaged-file texts (F1, F3, F6): the same reason.
4. Read of the candidate lines, plus `farmroute.go:298-316` and a list grep: context held neither.
5. Grep for guard-step and early peer check texts (F7): `farmdoc.go:245` and other docs were not in context.
