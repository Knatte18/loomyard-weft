```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out as proposed (F1–F4).

**Findings**

1. **MEDIUM**: F3's justification is false, and the fix copied it into the code and the summary.
   - Changed text:
     - The `internal/gateslot/chooser.go` comment above `retained`: "A holder's or waiter's figure only makes this machine look busier, so an old one keeps no run off the farm."
     - `_lym/landing/summary.md`, Design decisions, last bullet: "an old figure for one only makes this machine look busier, so it keeps no run off the farm."
   - The claim holds only against F3's premise case, where the bounded figure is 0. When recent runs exist, `retained` also pulls older runs into the latest-20 median (`latest` walks back until it has `historyRuns` walls), and those can lower it.
   - Concrete case: this machine's holder tier and key has 17 runs of 100 s from two days ago and 3 runs of 600 s from the last day. The bounded median is 600 s and the retained median is 100 s. A holder started now reads as freeing in 100 s instead of 600 s. This machine then looks less busy because of old runs, and a farm finishing in, say, 300 s loses the run.
   - The same applies through the new order in `expected`. With only 1–2 recent runs of the key here, `retained` can reach 3 or more old, short local runs of the key and use them ahead of the farm's recent figure for it.
   - The reverse direction also exists. An old, slow holder figure keeps runs off this machine past a day, which sits uneasily beside the F4 sentence in `doc.go`, "keeps runs off that host for at most a day". The following `doc.go` lines about holders only partly qualify it.
   - A sound change keeps the bounded figure for a holder or waiter whenever the bounded history has one, and falls back to `retained` only when the bounded figure is 0. That resolves F3's premise (a held slot reading as free) without letting old runs dilute recent ones. The two sentences above, the `ChooseMachine` doc line and the `doc.go` line would need to match.

2. **F1, F2, F4**: no further findings.
   - F1: I walked the new order against the table rows and the two changed or added rows and found no wrong result. A host with borrowed figures ties and goes to the farm, which matches the stated aim.
   - F2: the rewritten Cause figures agree with the run records shown in context (458/456/1241 s with hundreds of failures; five septim runs of 82–158 s between 08:43 and 09:02).
   - F4: no issue beyond the holder point in finding 1.

I made no tool calls and created no throwaway repositories.
