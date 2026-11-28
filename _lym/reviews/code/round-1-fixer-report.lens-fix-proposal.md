```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F1, F2, F4–F9); F3 excluded.

1. **LOW**: F1, new `LoomRecordWriteEngine` in `internal/shedrecipe/registry.go`.
   - The proposal adds an exported engine constant but leaves the package doc's list of such constants stale.
   - Evidence: `internal/shedrecipe/doc.go`, section "The loom engine sets", reads "LoomRecordEngines, LoomSeedEngine, LoomBuildEngines and LoomFinalizeEngine name the engines of a loom recipe's rows." `LoomRecordWriteEngine` is missing, and the fix did not touch `doc.go`.

2. **LOW**: F6, `_lym/landing/summary.md` "**Blast radius:** batten".
   - Replacing `loom` with `batten` still names less than the diff can break, now from the other side.
   - Concrete case: a defect in `refuseMissingStoredRecord` refuses or admits `lym loom start` and `step` in a hand-made pair, which batten's guard never touches. A defect in `entryRecordRow` breaks the `lym loom decision` verbs. A reader of "batten" would think both are unaffected.
   - The finding's own text allows "whatever single word the final-summary spec allows that covers both". The spec asks only for "one word naming what breaks if the change is wrong, such as a module, a role or `board`", so a covering word such as `runs` is allowed.

I found no breakage in the F2, F4, F5, F7, F8 or F9 proposals. F9's single quotes would still fail on a path holding an apostrophe, but the unquoted form failed there too.

Tool calls (1 of 6):
- One Bash read of `NeedsStoredRecord` in `recipekeys.go`, `WriteSeed` in `shedrun/seed.go` and lines 14-24 of `shedrecipe/doc.go`. My context held none of these bodies.
