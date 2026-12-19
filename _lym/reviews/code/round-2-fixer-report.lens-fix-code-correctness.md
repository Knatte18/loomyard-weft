```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of this round's fix (commit e58591b5c and the change-description edit).

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, `## Design decisions`, set against the fix's new `HandOverRequest.Context` and `OriginBattenStatus` text. The design decision is now false for the hand-over.
   - It says: "The fabric verbs need the context only at their entry admission. Every call under that admission passes at once, and the admission's marker covers the verb's calls in flight."
   - `HandOverTips` takes no entry admission. `runHandOver`'s only lock is the teardown lock, and the fix works by setting `reader.network = req.Context`, so each remote call waits at the gate and is marked on its own, including while the teardown lock is held. `OriginBattenStatus` likewise has no admission.
   - The preceding line says the fabric verbs take the context "as an options field rather than a new parameter", but `OriginBattenStatus` gained a `ctx` parameter.

2. **LOW**: `internal/pairteardown/handover.go`, `Context: push.Context` in the `HandOverRequest` literal. No test fails if this line is removed, and its absence is F2's own defect on the tips pushes.
   - The new battencli hand-over row is cancelled at `readOriginBattenStatus` and never reaches `HandOverTips`.
   - The `broadmerge_test.go` assertion builds `HandOverRequest` itself.
   - If the report names what was red-checked, it should say this line was not.

I found nothing else wrong in the code paths:
- A nil `Context` leaves `reader.network` nil, so other callers behave as before.
- Both callers of `readOriginBattenStatus` pass `push.Context`.
- The hand-over flow takes its repository handles from the reader, and `runChecked` carries the handle's context.
- The three breaks the fixer made each failed their new assertion.

Tool calls:
- grep of `gitrepo/gitrepo.go` and `push.go` for the context on remote calls: my context did not show these method bodies.
- grep of `PATTERN*.md` for admission rules: no pattern file had been read; it showed no rule bearing on this.
