```yaml
lens: code-correctness
outcome: reported
```

**Functions/branches — case run — verdict**

- `arbiterstop.Eligibility` budget cause pending → admitted. Correct.
- `Readers.AutonomyLevel` nil reader → `AutonomyOff`. Correct. Real reader on a failed config read → `hubgeom.Autonomy` returns `AutonomyOff` (see F2).
- `CheckStop` refused stop → returns the stop, empty brief. Correct.
- `NewReaders.EscalationFacts` non-Bouncer producer → not found, nil. Correct.
- `RuleBudget` unreadable → both closed, one reason. Correct. Green at true → accept open, continue closed. Correct. Live red with no open BLOCKING → continue open. Correct. OpenBlocking=[k1,k2], one deferred finding → accept open (see F1).
- `budgetFacts` EscalationFacts errs → error propagates; prompt renders both closed; precondition hands on. Correct.
- `budgetPrecondition` recorded accept at false → refused. Correct. No decision recorded → not refused (earlier `pending` check covers). Correct. Refused decision → hand-on leaves the decision file on disk (see F3).
- `DeferredNote` accept with open BLOCKING at closed scope → note. Correct. `ScopeClosed` errs → `Judge` errors → driver hands back "refused". Acceptable.
- `deferredNoteSlug` 46-char slug → 16-char prefix + `-deferred-` (10) + 6 hex = 32 ≤ `MaxSlugLength`. Correct. Prefix cut just after a dash → trimmed. Correct.
- `goDriver.arbitrate` FileNote errs → hand-back before settle record. Correct. Re-attach after restart → same slug, upsert idempotent. Correct. Parent resume after failed filing → no note filed (see F6).
- `circlingVerb` unattended accept: facts err non-malformed → refuse. Correct. Malformed → falls to record's malformed refusal. Correct. Not found → falls to `ErrNotEscalated`. Correct. Hold found → refuse. Correct. Decision cause with only decision-class open BLOCKING → passes (see F7).
- `finalizeCirclingVerb` unattended: `ErrNoFixReviewHalt` → mapped to not-at-halt refusal. Correct. Other error → retry refusal. Correct. Empty findings → accept. Correct.
- `unattendedAcceptHold` decision cause → `slices.Clone` keeps facts unmutated. Correct.
- `blockingEscalationDetail` ledger read error → `unreadable` true. Correct. `Unattended` nil func → reads false. Correct.
- `escalate` cause budget no detail → marks unreadable; every budget `escalate()` site is an unread input or an existing record not rewritten. Correct.
- `escalationState` LiveRed errs → unreadable. Correct. Called after `liveRedDetail` already read the seam → second independent read (see F5).
- `escalateWith` record already exists → marks not rewritten. Correct, but see F4 for pre-upgrade records.
- `readEscalation`/`readEscalationHeader` refactor → same checks, same order. Correct.
- `ReadEscalationFacts` missing ledger → named in Unreadable. Correct. Malformed decision file → error. Correct. Record without new keys → reads readable and green (see F4).
- `deferredBlockingFindings` missing report → nothing deferred. Correct. Report older → nothing. Correct. Never-spawned → nothing. Correct. Stat/read error on report → swallowed as nothing deferred (safe direction). Correct. Freshness by mtime after a fresh checkout → see F8.
- `budgetContinueSpent` current round's own continue → excluded (`earlier < round`). Correct. New generation archives the run dir (`internal/shedadapters/doc.go:201`) → count resets per segment. Correct.
- `FixReviewOpenFindings` halt not review-capped → `ErrNoFixReviewHalt`. Correct.
- `Prompt` empty autonomy / empty budget facts → `false` / `none`. Correct.

**Findings**

- F1 — MEDIUM — design — `internal/arbiterstop/budget.go:244` — `RuleBudget` opens the accept when any BLOCKING finding is deferred (`len(facts.Deferred) > 0`), not when every open BLOCKING entry is; the Go check (`budgetPrecondition`, `internal/shedarbiter/budget.go:97-98`) therefore lets an arbiter accept go on with undeferred BLOCKING findings still open, against D6's bound "only when every open BLOCKING finding was deferred", leaving the arbiter's own matching in the prompt as the only guard. Evidence: `budget.go` lines 239-249.
- F2 — MEDIUM — design — `internal/loomcli/wiring.go:406`, `internal/loomcli/circling.go:336`, `internal/arbiterstop/arbiterstop.go:113` — the unattended bound reads the level through `hubgeom.Autonomy`, which returns `AutonomyOff` on any read failure (`internal/hubgeom/autonomy.go:72-74`), so on an `unattended` task whose level read fails the accept verb skips its refusal, a non-`blocking_escalates` perch auto-accepts over an open BLOCKING entry, and the arbiter is told `false`: the bound fails open rather than refusing.
- F3 — MEDIUM — design — `internal/shedarbiter/budget.go:102` with `call.go:384` — a resume over a closed decision is handed on, but the arbiter-recorded accept/continue file stays pending on disk and the hand-on text says `lym loom resume` applies it, so at `false` the parent's routine resume lands an arbiter accept D6 says the arbiter never makes ("accepts none"), and no deferred-findings note is filed on that route.
- F4 — MEDIUM — design — `internal/shedadapters/escalation.go:486-487` / `escalationfacts.go:163` — an escalation record written before this change has no `unreadable`/`live_red` key and reads as readable and green, so a pending budget escalation raised before the upgrade over an unread input or a red live gate reads clean: with no open BLOCKING ledger entry `RuleBudget` opens the accept at `true`, and under `unattended` the accept verb passes a round whose gate was red. `escalateWith` never rewrites an existing record, so these are never corrected.
- F5 — LOW — design — `internal/shedadapters/bouncer.go:1462-1464` and `1520-1523` — `liveRedDetail` reads `LiveRed`, then `escalateWith(..., false, ...)` reads it again in `escalationState`; if the first read errs and the second succeeds green, the brief says the live report could not be read while the record carries neither mark, and the facts then report every input read and a green gate. The first read's result should be passed through.
- F6 — LOW — design — `internal/sheddriver/drive.go:722-724` — after a failed `FileNote` the hand-back names only the note's slug, not its title or body, while the way forward asks the parent to file it by hand then `lym loom resume`; a parent that just resumes lands the accept with no note, and nothing re-files it.
- F7 — LOW — design — `internal/loomcli/circling.go:239-241` — under `unattended` the accept at a decision escalation exempts open decision-class BLOCKING entries, which stay open in the ledger when the round passes, against D6's "nothing lands a round with an open BLOCKING finding"; the verb does not check that the decisions were recorded.
- F8 — LOW — design — `internal/shedadapters/escalationfacts.go:222` — fixer-report freshness compares modification times; a checkout/restore sets every file's mtime to checkout time, so a stale report left by a rewritten review can read as current and list deferrals.

Tool calls:
1. Read `hubgeom.autonomyReadFailed`, `roundReviewPath`/`roundFixerReportPath`, Bouncer `ReportName` wiring and the generation notes in `shedadapters/doc.go` — my context lacked the level a failed autonomy read returns, whether the review filename matches `ReportName`, and whether a generation resets the run directory.
