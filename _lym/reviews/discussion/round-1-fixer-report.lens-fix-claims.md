```yaml
lens: fix-claims
outcome: reported
```

Task: check each bound, behaviour, count and code fact that the fix added or rewrote in `_lym/discussion/decision-record.md` against the code at HEAD.

no findings

What I checked:
- **D8 tick bound:** `notice_probe_s` is batten's probe key. It is documented at `internal/dobbyengine/loop.go:108`, and `triageGapBound` and `idleCeiling` exist as named.
- **D3 unread level of the arbiter's budget accept:** setting this to `off` matches today's code. `arbiterstop.Readers.AutonomyLevel` reads `AutonomyOff` when there is no reader (`internal/arbiterstop/arbiterstop.go:164-169`), and `RuleBudget` opens the accept only at `AutonomyOn`.
- **D3 unread level of the two `held` rows:** `full` matches the circling refusal text "full or does not read".
- **D2 mails:** the hub-wide walk mails through `notifyReinterpretations` and the local carry through `notifyCarried` (`internal/hubreconcile/reinterpret.go:95,158`). Each mails the hub's orch when it has lines to report, which the criterion's fixture provides.
- **D2 profiles reinterpretation:** it sits beside `dobbyengine.ProfileAutonomyFullReinterpretationID`, as stated (`internal/configreg/configreg.go:181`).
- **D9 note sweep:** the claim that the sweep takes a note past `beam.triage_wait_h` agrees with `contracts/orchrole/role-autonomy.md:180-185`.

Tool calls beyond my context:
1. Grepped `notice_probe_s`, the `RuleBudget` callers and the mail sites in `hubreconcile/reinterpret.go`. I had not seen where the probe key is owned, where the arbiter gets its level, or how the walk mails.
2. Read `shedarbiter/budget.go:38-50` and grepped the `AutonomyLevel` readers, to find the arbiter's level source.
3. Read `arbiterstop/arbiterstop.go:155-180`, to see what the arbiter reads when the level does not read.

I created no throwaway repositories.
