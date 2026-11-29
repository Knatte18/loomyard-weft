```yaml
lens: code-tests
outcome: reported
```

**Per behaviour → the test that pins it**

- `Eligibility` admits `budget` → `TestEscalationEligible` row "pending budget"; `TestHoldReading` row "awaiting at a budget escalation with no attempt".
- `CheckStop` carries the autonomy level; nil reader reads off → `TestCheckStop_CarriesAutonomy`.
- `NewReaders` wiring of `Autonomy` (via `hubgeom.Autonomy`) and `EscalationFacts` (not-found at a non-Bouncer row) → none.
- `RuleBudget` accept/continue open per level and facts → `TestRuleBudget`.
- `escalationHeader` marks `unreadable`/`live_red` round-trip, key omitted when unset → `TestEscalation_StateRoundTrip`.
- `escalateWith`/`escalationState` marks written at each call site: no-detail budget → unreadable (`TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched`, `TestBouncer_SoftCapRule` unparseable/prev-ledger/prev-decision rows); red live → live_red (`TestBouncer_AutoAccept` live-red row, `TestBouncer_SoftCapRule` red row); LiveRed seam err → unreadable (`TestBouncer_AutoAccept` "cannot be read" row); unreadable ledger → unreadable (`TestBouncer_BlockingEscalatesAnUnreadableLedger`); existing record not rewritten → existing `escalated`/`preRecord` rows.
- `Unattended` makes the Bouncer settle as with `BlockingEscalates` (auto-accept path) → `TestBouncer_AutoAccept` three Unattended rows (true escalates, true clean accepts, false leaves auto-accept). softCapRule path and `escalateUndecided` (decision) path → no Unattended row (shared `blockingEscalates()`; not reported as a gap).
- `ReadEscalationFacts` (deferral, freshness, never-spawned, spent/automatic/circling continue, recorded decision, unreadable/missing ledger, unparseable review, marks, not-found, malformed decision) → `TestReadEscalationFacts`. An earlier round's decision file that does not read (budgetContinueSpent error → Unreadable) → none.
- `budgetPromptFacts` (level, accept/continue lines, facts error, `none` for non-budget) → `TestCall_SpawnPath` budget rows, `TestPrompt`.
- `budgetPrecondition` (accept closed at false, spent continue, facts error, accept at true goes on) → `TestCall_VerdictOutcomes` four new rows.
- `DeferredNote` (closed/open scope, no open BLOCKING, continue, closed accept, long slug, same slug on second Judge) → `TestSeam_JudgeDeferredNote`. ScopeClosed read error → none.
- Driver files note before going on; failed filing hands back → `TestGoDriver_Settle` two new rows.
- `boardNoteFiler` (loom driver wiring of `FileNote`: UpsertTask kind note, same-slug second filing rewrites, board accepts the derived slug) → none.
- `Env.Unattended` wired in `loomcli/wiring.go` from `hubgeom.Autonomy` → none (envkit fills a stub; battencli lists it intentionally nil).
- `circlingVerb` unattended accept refusals (open BLOCKING, red gate, unread input, decision-class exemption both ways, accept at true over BLOCKING, unattended continue) → `TestCirclingVerb_Refusals`, `TestCirclingVerb_Records`. A non-malformed `escalationFacts` error refusing with "re-run the verb" → none. Malformed facts falling through to `record`'s refusal → none.
- `finalizeCirclingVerb` unattended: open findings refuse → `TestCirclingVerb_Refusals` Finalize row; no findings / level true over findings accept → `TestCirclingVerb_AcceptsFinalizeFixReviewHalt`. `fixReviewFindings` error (ErrNoFixReviewHalt or other) refusing without accepting → none.
- `landingshed.FixReviewOpenFindings` (returns findings; `ErrNoFixReviewHalt` on other halt; read error) → none.
- `circlingState.preRun` wiring of `autonomy`, `escalationFacts`, `fixReviewFindings` → none.
- `arbiterDepsFor` `ScopeClosed` → `scopeClosedAt` (note fires at Code-Review and after) → none (only fakes answer it).

**Findings**

1. MEDIUM — design — `internal/landingshed/fixaccept.go:59` — `FixReviewOpenFindings` has no test: neither its `ErrNoFixReviewHalt` path nor its findings result is pinned, and it is the only read standing between an unattended Finalize accept and landing open findings. Evidence: grep of `*_test.go` for `FixReviewOpenFindings` → none; `internal/landingshed/fixaccept.go:62-70`.
2. MEDIUM — design — `internal/loomcli/drivewiring.go:367` — `boardNoteFiler`, the loom wiring of `ArbiterSeam.FileNote`, has no test: nothing pins the upsert as kind note, the rewrite of a same-slug second filing the comment promises (line 363), or that boardengine accepts the derived slug (charset/reserved names beyond the 32-char length check in `TestSeam_JudgeDeferredNote`). Evidence: grep for `boardNoteFiler|FileNote` in test files outside `sheddriver/drive_test.go` → none.
3. MEDIUM — design — `internal/loomcli/wiring.go:949` / `internal/arbiterstop/arbiterstop.go:241` — no test drives the production autonomy wiring: `Env.Unattended` in `loomcli/wiring.go`, `NewReaders`' `Autonomy`/`EscalationFacts` readers, and the `circlingState.preRun` readers (`loomcli/circling.go:336-344`); a regression (wrong slug, nil) would silently read `false`, reopening the unattended Bouncer auto-accept and the arbiter prompt naming `false`. Evidence: grep of loomcli tests for `Unattended` shows only `circlingFake` rows; no test calls `NewReaders` and asserts `Autonomy`/`EscalationFacts`.
4. LOW — design — `internal/loomcli/circling.go:136-146` and `:209-219` — the unattended error paths are uncovered: a non-malformed `escalationFacts` error (should refuse with `circlingWayRetry`), the malformed fall-through to `record`'s refusal, and a `fixReviewFindings` error (ErrNoFixReviewHalt / other) that must refuse and never call `acceptFinalize`. These are the "refuse rather than fall through to an accept" cases under `unattended`. Evidence: `internal/loomcli/circling_test.go` has no `factsErr:` or `fixFindingsErr:` rows (grep), though `circlingFake` declares both fields.
5. LOW — design — `internal/shedadapters/escalationfacts.go:253-263` — no `TestReadEscalationFacts` row for an earlier round's decision file that does not read, so nothing pins that `budgetContinueSpent`'s error lands in `Unreadable` rather than leaving `ContinueSpent` false. Evidence: `internal/shedadapters/escalationfacts_test.go` (malformed-decision row covers only the latest round, which is an error return).
6. LOW — design — `internal/shedarbiter/budget.go:108` — `DeferredNote` has no row where `ScopeClosed` errs, so the error surfacing from `Seam.Judge` is unpinned. Evidence: `callFixture`'s `ScopeClosed` is hard-wired to a nil error (`internal/shedarbiter/call_test.go`, `deps()` ScopeClosed line).

Tool calls:
1. grep of test files for `boardNoteFiler`/`FileNote`, `FixReviewOpenFindings`, loomcli `Unattended`, `NewReaders`/`EscalationFacts`, `factsErr`/`fixFindingsErr`, `scopeClosedErr`/`deferredNoteSlug` — my context held the diff's tests but not a repository-wide search of other test files for these symbols.
