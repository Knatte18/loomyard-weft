```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set — for each finding whose premise is a set, I reran its search across the plan and checked that the fix covers every member.

Findings left unchecked: none (F16, F17 and F18 all rechecked).

- **F16 (sites that state the pass and backoff rule):** fully covered.
  The only statements of the rule are the overview's Shared Decision and card 11, and both are changed.
  Card 13:59 still holds after the change: the redial after a loss waits out no backoff.
  So does card 15:63: a server holding a wrong token is refused.
- **F17 (production callers of `runTier`, and plan text routing `runListed` through the executor):** fully covered.
  `internal/gatecli/run.go:648` is the only production caller, and card 7 now keeps it there.
  No other card says `runListed` goes through the seam; overview lines 9 and 22 speak only of "each tier attempt".
- **F18 (card 9's new functions with no production caller):** fully covered.
  Card 13 uses `Mux` and `Serve`, and card 11 uses `Handshake` and `Send` for `Hello`.
  Only `Register` needed the allowlist entry, and card 9 is the only card that names `testOnlyCodeAllowed`.

LOW. Card 9's ImpactSummary (`_lym/plan/09-farmwire-conn.md:69`): the edit dropped a conjunction.
It now reads "Adds the connection layer to a new package one declared-loop entry and one temporary dead-code allowlist entry".
The old text had "to a new package and one declared-loop entry", and the replacement removed that "and" without putting it back.
It should read "to a new package, one declared-loop entry and one temporary dead-code allowlist entry".

Tool calls:
1. One grep over `_lym/plan/0*.md` and `_lym/plan/1*.md` for `runListed`/executor, the backoff and failed-pass wording, and the allowlist names. My context held only the cards the fixer read (7, 9, 11 and an overview snippet), not the rest of the plan.
