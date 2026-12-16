```yaml
lens: fix-claims
outcome: reported
```

Fork task: check that the claims the fix added or rewrote hold against the code at HEAD.

**[MEDIUM] D2's arbiter bullet, and the D2/D3 acceptance criterion: the arbiter does not always try the continue before handing on**

The changed text:
- D2: "The segment's one continue past a spent budget stays, and the arbiter takes it first: it hands a round to the run's parent only once that continue is spent or refused."
- Criterion: "that one with an undeferred BLOCKING finding or a red gate goes to the parent once the segment's one continue is spent".

The arbiter's prompt hands two kinds of round on without trying the continue:
- **Unreadable input.** The first budget rule in `contracts/stencils/loom/loom-template-arbiter.md:213` says "hand on with neither accept nor continue". `RuleBudget` agrees: it returns early at `internal/arbiterstop/budget.go:37-38` and leaves the continue closed.
- **Every open BLOCKING finding deferred, accept closed.** Line 216 says "When every one is deferred and the accept is closed, hand on". The continue comes only later, under "Otherwise" at line 217. With a red gate, `RuleBudget` closes the accept (`budget.go:44-45`) but leaves the continue open (`budget.go:55-61`), and the arbiter still hands the round on.

So a red-gate round whose open BLOCKING findings are all deferred goes to the parent with the continue unspent. Both sentences need that case and the unreadable input named as exceptions, or the prompt's rule order changed.

Every other claim I checked holds:
- `budget-accept` reads `lym` at `halts` and `none` at `full` (`internal/stopclass/actions.go:294`).
- `blocking-escalate` reads `none` at `halts` (`actions.go:300`), and that verdict decides whether a spent budget escalates (`internal/loomcli/wiring.go:941`).
- `orchroute` reads the tick as fresh until `StaleAfter` passes (`internal/orchroute/runpost.go:129-130`, `internal/autonomyengine/tick.go:18-19`).
- `GoClient.ReadAll` hands over every unread message and marks them read together (`internal/creelcli/goclient.go:163-166`).
- `checkTriageStrand` refuses a write when the record is missing or names another strand (`internal/boardengine/triageguard.go:99-102`). Today's `TriageRecord` holds no deadline or attempt directory (`triageguard.go:21-28`), which supports the claim about records left by an older build.
- `carryAutonomyLevels` runs once per machine behind a marker beside the build stamp (`internal/hubreconcile/reinterpret.go:199-209`).
- The five `noOverride` rows, the `research-note` row's text, `offerFingerprint`, `intakeStart`'s output, `listIntake`, and the `adoptHolds` and scheduling gates in `loop.go` were all confirmed earlier in the context.

I created no throwaway repository.

Calls made, each for something the context lacked:
1. Read `triageguard.go` (record struct, `checkTriageStrand`), the `ReadAll` doc comment and `orchroute` freshness, to check the triage-record, mailbox and tick claims.
2. Grepped `blocking_escalates`/`BlockingEscalates` and the arbiter stencil, to check the soft-cap and continue-order claims.
3. Grepped `ActionBlockingEscalate` callers, `orchroute` tick use and the stencil's continue lines, to find where `blocking-escalate` gates escalation and how the tick is read.
4. Read `runpost.go` and `FreshAt` plus the arbiter stencil's budget lines, to confirm the `StaleAfter` claim.
5. Read the arbiter stencil's budget rules at lines 211-226 and the `SpentBudgetEscalates` wiring, to check the "continue first" claim.
