---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "_lym/landing/summary.md now names TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet under `## To check by hand` with its call; the test passes on this tree (lym gate test --tier 0 ./cmd/lym, 1 passed)."
  - id: F2
    status: open
    answer: Held by the parent and not ruled in scope; no added entry settles it, so it is carried with its class. The arbiter's ruling on F2 accepts the narrowing and leaves no fixer work.
  - id: F3
    status: resolved
    answer: internal/shedengine/run.go now takes the run lock with lock.AcquireWriteLockWithin(s.LockPath, lock.ProbeGrace) in both Run and Step, keeping the ErrShedBusy refusal.
  - id: F4
    status: open
    answer: The ruling narrows it to the change description bullet, which _lym/landing/summary.md:41 still carries unchanged.
  - id: F5
    status: resolved
    answer: The childDriving and childHaltQuiet docs in internal/battencli/dobbyreads.go now state the lock-record and marker conditions themselves.
  - id: F6
    status: resolved
    answer: internal/dobbyengine/doc.go keeps the sentence that either run keeps the loop waking at the probe interval, and the file stays at the 1000-line cap.
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: decision
    location: internal/battencli/dobbyreads.go:537
    summary: The llm-driver reading counts only a held run lock, so a live llm driver between two steps still reads as not driving and keeps its probe passes; the goal asks for a reading of a live llm driver.
    fix: "Two choices for the run's parent. Accept the narrowing, as the arbiter's ruling on F2 already does (\"Accept the narrowing. Only a child whose run lock is held inside an llm driver's step reads as driving, and between steps a live llm driver keeps its probe passes, as the change description already says. No fixer work is left.\"), with the gap on the board as note dobby-pass-wave-followup-0ae4d0. Or build a process-free liveness reading of the llm driver strand between steps, which no record holds today."
  - id: F2
    carries: F4
    severity: LOW
    class: consistency
    location: internal/battenshed/innerrun_haltquiet.go:91
    summary: "The fix site is _lym/landing/summary.md:41: the design bullet beginning `A halted child whose driver strand is live has an unspent revive` still claims every live strand keeps its probe passes, though HaltQuiet reads a `none` revived marker as spent even when a strand appears later in the halt."
    fix: "In _lym/landing/summary.md, under `## Design decisions`, replace the two lines `- A halted child whose driver strand is live has an unspent revive and keeps its probe passes.` and `  The pass must still catch that strand's death and revive it once.` with `- A halted child whose driver strand was live when a pass first saw the halt has an unspent revive and keeps its probe passes,` then `  so the pass still catches that strand's death and revives it once.` then `  A strand that appears after a `none` revived marker is revived only at the next status write or due re-step,` then `  which never comes for a hand-back halt.` No code change. This carries out the arbiter's ruling on F4: \"Accept the delay. The next round's fixer narrows the change description's design bullet that begins `A halted child whose driver strand is live has an unspent revive` so it holds only for a strand present when the pass first saw the halt, and says that a strand appearing after a `none` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt. No code change.\""
---

### [LOW] Live llm driver between steps still keeps its probe passes

**Location:** `internal/battencli/dobbyreads.go:537`

**Issue:** `childDriving` reads the Go driver lock and the run lock, and an llm driver holds the run lock only inside a step.
Between steps the child reads as not driving.
The finding is held by the parent, and no added entry settles it, so it is carried unchanged in class.
The arbiter's ruling accepts the narrowing and leaves no fixer work.

### [LOW] Change description still claims every live strand keeps its probe passes

**Location:** `internal/battenshed/innerrun_haltquiet.go:91`, with the fix site at `_lym/landing/summary.md:41`

**Issue:** `HaltQuiet` treats any found revived marker as a spent revive, `none` included.
`reviveDeadDriver` writes `none` when the first pass sees no strand and leaves it when a strand later reads live.
The halt then reads quiet, so that strand's death waits for a status write or a due re-step.
The arbiter ruled the delay accepted and asked the next fixer to narrow the summary bullet.
The round-1 fix commits (F3, F5, F6) did not touch `_lym/landing/summary.md:41`, which still reads `A halted child whose driver strand is live has an unspent revive and keeps its probe passes.`

## Rejected

- The F3 fix in `internal/shedengine/run.go` makes every shed `Run` and `Step` wait up to `lock.ProbeGrace` (250ms) before refusing as busy.
  The refusal and its way forward are unchanged, and `Step`'s doc ("refuses with ErrShedBusy while another driver holds the lock") still holds.
  `goto.go` and `failedstop.go` still try-acquire the same lock, but they are operator verbs racing a microsecond probe, so no BLOCKING defect is reachable from the changed hunks.
- The F5 and F6 doc edits in `internal/battencli/dobbyreads.go` and `internal/dobbyengine/doc.go` are self-contained, keep the trimmed bullets' meaning and leave `doc.go` at the 1000-line cap.
- `go vet` over `internal/battenshed`, `internal/battencli`, `internal/dobbyengine` and `internal/shedengine` is clean.
