---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:666
    summary: leadsBatch clears a fixer-change run's failed outcome before a batch is known to form, so the mergeNeedsSession and conflicted-leader paths free the lock with an outcome-less entry that still holds a fixer change, which another leader then takes into a chain and gates before judgeMember leaves it out
    fix: "In internal/landingshed (package landingshed), restore the failed outcome before the lock is freed on the two lead paths that free it after leadsBatch cleared it. At finalize.go:666, inside `if needsSession {`, and at finalize_batch.go:299, inside `if slices.Contains(chain.Conflicted, leader) {`, call `fz.holdsFixerChange()` first; when it reports true, call `fz.keepOutOfBatches(ctx)` (finalize_queue.go:215, which sets OutcomeFailed at the task head when the entry has none) and return its ending when non-nil, before `fz.freeLock()`. A run with no fixer change keeps its current behaviour there. Add one sentence to the leadsBatch doc comment saying the cleared outcome is restored when the lead frees the lock. Unverified: that no other way out of leadBatch frees the lock with the outcome still cleared; the bisectBatch culprit path sets failed itself, and the alone path's fixer runs keepOutOfBatches at finalize.go:1379 and 1463."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/finalize.go:241
    summary: The Finalize doc comment still says a run whose attempt record holds a fixer change leads no batch, which leadsBatch now contradicts for a change this pass's pre-verify passed at the task head
    fix: "Replace finalize.go:241 with: `// A run whose attempt record holds a fixer change joins no batch, and leads one only once this pass's pre-verify passed at its task head.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-landing.md:30
    summary: "The added Leader line says \"such a run\", pointing back to a run that takes the lock with no outcome, but a run holding a fixer change takes the lock with outcome failed"
    fix: "Replace the line `So does such a run whose fixer change its pre-verify passed at its task head, with its outcome cleared.` with `So does a run with outcome failed, whose work the parent does not hold, whose fixer change its pre-verify passed at its task head; its outcome is cleared.`"
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The change description explains the 13:40 incident but says nothing of the earlier same-day pair the Goal's Seen section names, whose separate verifies the Goal's Idea also asks to explain
    fix: "In the opening section of _lym/landing/summary.md, add one sentence saying whether the earlier pair (`intake-real-issue-filter` and `farm-compiler-crash-as-failure`, verifying side by side and restarting when the parent moved) had the same cause, a holder with a fixer change whose pre-verify no longer stood. If the cause is different or unknown, say so in that sentence."
---

### [MEDIUM] A cleared outcome leaks out when the lead frees the lock

**Location:** `internal/landingshed/finalize.go:666`, `internal/landingshed/finalize_batch.go:258` and `:299`

**Issue:** `leadsBatch` clears the run's `failed` outcome as soon as it decides the run may lead (finalize_batch.go:258), before `takeBatch` and `leadBatch` know whether a batch forms.
Two paths then free the lock with the entry outcome-less while its attempt record still holds the fixer change:
`mergeNeedsSession` at finalize.go:666-668, and the leader's own link conflicting at finalize_batch.go:299-301.
During that unlocked window `takeBatchEntries` (finalize_batch.go:93) takes the entry into another leader's batch, since it filters on the outcome alone and `batchMember.stands` reads no fixer change.
`judgeMember` refuses the run only in `landPrefix`, after the chain gate ran (finalize_batch.go:711), so the other leader spends one full verify on a chain holding the unjudged change and then rebuilds.
Nothing lands wrongly, but this contradicts `doc.go`'s rule that an entry with no outcome gets `failed` before its run works with the lock freed, so no leader takes it meanwhile.
The batch-of-one and budget-only paths stay under the lock and are sound: a failing alone gate runs `keepOutOfBatches` before its fixer.

### [LOW] The Finalize doc still forbids a fixer-change leader

**Location:** `internal/landingshed/finalize.go:241`

**Issue:** The line reads "A run whose attempt record holds a fixer change leads no batch and joins none."
`leadsBatch` now lets such a run lead once this pass's pre-verify passed at its task head, as `doc.go` and the `landUnderLock` doc already say.

### [LOW] The pattern's Leader bullet contradicts itself

**Location:** `pattern/PATTERN-landing.md:30`

**Issue:** "So does such a run" refers back to "the run that takes the lock with no outcome".
A run holding a let-through fixer change has outcome `failed` (`keepOutOfBatches`, finalize_queue.go:233), and `actOnOutcome` sends it on as `queueAlone`.
The Batch bullet carries the declared `PATTERN-landing` text correctly; only this added Leader line is off.

### [LOW] The earlier same-day incident is not explained

**Location:** `_lym/landing/summary.md`

**Issue:** The Goal's `## Seen` names two incidents: the 13:40 pair, and an earlier pair that verified side by side and restarted when the parent moved.
The summary diagnoses the first: a holder with a fixer change never led.
It does not say whether the earlier pair had the same cause, though the Goal's `## Idea` asks why a holder's batch did not take a queued run, and that question covers both incidents.

## Focus verdicts

- `leadsBatch` and `queueAlone`: `queueAlone` covers outcome `failed` only; `conflict` maps to `queueMergeFirst`, which still leads nothing.
  A `failed` run with no fixer change returns `action == queueLead`, which is false, so the old guard holds for the no-fixer-change path.
- Clearing the outcome early: see F1.
  Batch of one, budget-only and spent rebuilds land alone under the lock, and a gate failure there restores `failed` before the fixer.
- `preVerifiedAtTaskHead`: `preVerify` resets `fz.preVerified` at the top of every pass, and sets it only after a passing gate that left the head unchanged.
  It cannot be stale, from an earlier pass, or set by a failing result, so a match at the task head means a gate pass judged the change.
- `bisectBatch`: `holdsFixerChange` reads the attempt record's `Baseline`, not the queue outcome, so it still reports the change after the clear.
  Leader-first is correct: a chain of 2 gates the same prefix as halving, a chain of 1 never bisects, and a passing leader prefix falls back to halving.
- Queue order: the summary explains the waiter's later lock as the holder rejoining at the front on its return from the fixer, so no code change is due.
  The earlier pair is left unexplained: see F4.
- The new subtest: at the base, a `queueAlone` leader never led, so its second gate run was on the branch and the waiter stayed unlanded, which fails the test.
  The assertions on a detached second gate run and the waiter's `landed` outcome pin the leads-a-batch behaviour.
  The new bisection rows use hand-worked values (gates 1, 3, 2, culprit 2, landable 2) and are rows in the existing table.
- `PATTERN-landing`: the Batch bullet carries the declared text, with "current" added, and the Bisection and Alone bullets agree with `doc.go`. The Leader line is F3.
- File length: `finalize.go` has 1717 lines, which matches the ratchet; `finalize_batch.go` has 809, under the cap.

## Rejected

- Placing the new test in `internal/loomcli` rather than `internal/landingqueue`: `landingqueue` holds only the store and cannot drive a landing, and the Finalize queue integration test is where batch landings are tested.
- No test pins `bisectBatch` passing `holdsFixerChange` into the bisection: a break costs gate runs only, since halving still finds the culprit, so the rubric counts it as no critical gap.
