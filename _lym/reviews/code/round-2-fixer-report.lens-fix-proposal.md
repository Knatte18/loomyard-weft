```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposed F1 change (refuse when the seven-day window is at its limit) as carried out.

**Finding 1: `MEDIUM`**
- **Changed text:** the new seven-day branch in `refusal` (`internal/shuttleengine/claudeengine/forecast.go`). It also touches the new sentences saying a seven-day window at its limit refuses (`docs/reference/claude-accounts.md` Admission, `docs/overview.md`, `doc.go`, `_lym/landing/summary.md`).
- **Summary:** when no account admits, an exhausted account can still rank first and be launched on, ahead of an account that could still run. This leaves F1's premise ("it can rank first … launch onto an exhausted account") only partly resolved.
- **Concrete case:**
  - Account A has seven-day at 100 % with its reset ahead, an idle five-hour window and no block. It now refuses; `weekly_spend` is 0 and `window_room` is (95 − 0) / 5 = 19, so its total is 19.
  - Account B has five-hour at 96 % with 5 h left, no rate, seven-day at 10 % with 100 h left. It refuses; `window_room` is −0.2 and `weekly_spend` is at most 0.9, so its total is about 0.7.
- **Evidence:** `orderCandidates` (`pickorder.go`) sorts the unblocked candidates by `falseFirst(refusal != "")`, then by total. With both refusing, A comes first. `pickCandidate.reason` shows that a pick still takes the first one: "no account with a login admits the session, and it ranks first of them though …". So an `auto` pick launches onto A, which has no quota, although B has 4 points of its five-hour window left.
- **Scope of the fault:** the fix did not make this worse, since A also ranked first before it, when it admitted. Dobby's admission is fixed, because A no longer admits. The proposal only changes the admit flag, so the order among refusing accounts is untouched.
- **Possible change:** in `orderCandidates`, rank a candidate whose seven-day window is at its limit after the other refusing ones. The alternative is to record this as an accepted residual.

I found no other breakage from the proposal:
- **Pacing off:** the branch sits after the `!pacing.enabled` return.
- **Reset or absent week:** a week whose reset passed reads 0, and a lacking week is skipped.
- **Account view:** the `refusal(activeLaunch{}, …)` call in `accountverbs.go` prints the new reason correctly after "admits no session: ".

Tool calls:
1. Read `pickorder.go` whole and grepped for the callers of `refusal`, because my context lacked the order among refusing candidates.
2. Grepped around the `refusal` call in `accountverbs.go` and the pick wording in `claude-accounts.md`, because my context lacked both.

I created no throwaway repositories.
