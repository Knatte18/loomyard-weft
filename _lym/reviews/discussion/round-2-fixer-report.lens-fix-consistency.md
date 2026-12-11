```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 fix's changed text still agrees with the sibling decisions, criteria and cross-references around it (fix-consistency lens).

Siblings checked and found to agree:
- D2's no-account bullet, which the revival refusal points at as "the last bullet".
- D5's and D9's no-write bounds.
- The `github-api` bullet in D1.
- The D6 Constraint and its acceptance row.
- The D8 receiver rule and its rows.
- The D4 Bound and its tier1 row.
- The PATTERN Review row.
- The Open risks entries.
- The support log's walkthrough 4, bound-breaker 5 and Round 2 entries.
- The intake stencil's import and close flow (steps 4 and 5).

Findings:

1. LOW — Auto-mode assumptions and the support log's question ledger.
   - **Changed text:** the D1 outcome ("Tenting disables both, and the operator carries them out from a host shell"), D4's choice to declare the old-place window as a departure, and D6's cap of one line per budget kind.
   - **Summary:** these are three new picks between the review's options, but the question ledger got no entries for them. That makes the Auto-mode assumptions line stale.
   - **Evidence:** that line reads `D1, D4, D8 and D9 rest on further auto-picks, listed in the support log's question ledger.` The ledger still ends at Q14 and Q11; Q5 and Q6 make no mention of the intake and landing outcome, the departure, or the cap.

2. LOW — Acceptance criteria, the `docs/overview.md` Review row.
   - **Changed text:** the new D1 refusals of a marked Finalize landing, a marked `lym board intake close` and a marked `lym board intake import`.
   - **Summary:** the docs row was left as it was and names no board-intake or landing behaviour, though these refusals are new user-facing behaviour, just like the selfreport refusal that row does cover.
   - **Evidence:** the row reads `the githubclient, creel, dobby and selfreport rows state D4 to D9's behaviour`.

3. LOW — the `PATTERN-tent-exits` entry under `## PATTERN changes`.
   - **Changed text:** the rewritten entry text.
   - **Summary:** the entry was rewritten in this round and still lists the selfreport refusal as a tent-exit rule. It leaves out the refusals of the same kind that D1 now adds: no landing and no intake close from a tent.
   - **Evidence:** the entry still ends with `` `lym selfreport` refuses. `` and nothing else; D1 now says "Under tenting no intake close and no landing reaches GitHub from a tent".

4. LOW — Acceptance criteria and the D1 stencil bullet.
   - **Changed text:** D1's bullet "The intake stencil's close steps say that inside a tent an issue whose close refuses gets its `failed` line at once, with the refusal and the `close` payload, and no retry", together with the matching Scope line.
   - **Summary:** the record adds the stencil change to Scope, but no acceptance criterion covers it.
   - **Evidence:** the new tier0 row covers only the verbs' refusals, and no Review row names `contracts/stencils/beam/beam-template-intake.md`.

I made no further tool calls and created no throwaway repositories.
