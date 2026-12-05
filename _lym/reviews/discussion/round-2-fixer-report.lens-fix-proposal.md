```yaml
lens: fix-proposal
outcome: reported
```

Fork task: the fix-proposal lens. I challenged the reviewer proposals the fixer carried out (F14, F15, F17) and the fixer's own change for F16.

**[BLOCKING] D4: the granted continue at a cause-`budget` escalation hits the arbiter's existing budget ruling**
- Changed text: D4, "The Bouncer escalates such a round with cause `budget` … At an escalation at the hard cap whose segment holds a grant, of any cause, the arbiter runs `lym loom circling continue` below the raised cap". Also the D3 and D4 acceptance bullets that say "On a cause-`budget` escalation at the hard cap whose segment holds a grant, the arbiter records `continue`".
- Summary: Moving the grant onto cause `budget` puts it on a path where the arbiter already has a ruling. That ruling closes the continue once the segment's one continue past a spent budget is spent, and D4 does not say the grant overrides it.
- Evidence:
  - `internal/arbiterstop/budget.go:57`: `case facts.ContinueSpent: ruling.Closed = append(..., "the continue is closed: the segment's one continue past a spent budget is spent")`.
  - `internal/shedadapters/escalationfacts.go:192-203`: any earlier non-automatic continue of cause `budget` in the segment marks it spent.
  - `internal/shedarbiter/budget.go:63` renders that fact to the arbiter.
  - Concrete case: the orch or arbiter ran one budget continue earlier in the segment, and the round at the hard cap then escalates with cause `budget` and a grant. The arbiter's budget ruling reports "Continue: closed", so the arbiter hands on and the grant is spent with no extra round. This is the defect F15 meant to close.
  - The record should state that a grant opens the continue whatever `ContinueSpent` says, and add `internal/arbiterstop/budget.go`'s ruling to the readers of the grant.

**[MEDIUM] D4: the Bouncer's awaits-operator mark is listed as reading a grant that does not exist yet when the mark is written**
- Changed text: D4, "the loom review loop's cap, which is the Bouncer's `atHardCap`, read by its soft-cap window, its awaits-operator mark and its way-forward text".
- Summary: The Bouncer writes the escalation record, with its awaits-operator mark, notice and Reason, when it escalates. That happens before the driver records the grant, so the mark is computed against the old cap and says the round is the operator's alone.
- Evidence:
  - `internal/shedadapters/bouncer.go:1747-1758`: `awaitsOperator` is computed once and written into the record.
  - `bouncer.go:1732-1737`: a later call reads the mark back from the record and does not recompute it.
  - `bouncer.go:1778-1793`: at full, at the hard cap, with an open BLOCKING key, the result is true.
  - D4 also has "the driver records a grant … then sends the stop to the arbiter", so the order is escalate first, then grant.
  - The record needs to say who reads or rewrites the mark after the grant, or that the arbiter's eligibility ignores the mark when a grant is present.

**Outside my lens (one sentence):** The new operator-added entry says "Triage at full covers enhancement and feature notes" and adds a skip flag on notes, but the body (D9's triage row "as today") does not carry either; that is the consistency lens's call.

I found no concrete case against F14's removals, F17's split of the closing verb, or F16's every-dobby flush. One possible F17 objection: an `accept` below the cap passes the round's fixer changes to other findings without a review. I dropped it because the orch's accept in the archived hand-ons did the same.

Throwaway repositories created: none.

Tool calls:
- grep for `budgetContinueSpent(` callers: my context lacked who reads the spent-continue fact.
- `sed` of `escalationfacts.go:80-125`: my context lacked how `ContinueSpent` is assembled.
- grep for `ContinueSpent` readers: my context lacked the arbiter-side consumers.
- `sed` of `arbiterstop/budget.go` and `shedarbiter/budget.go`: my context lacked the arbiter's budget ruling that closes the continue.
