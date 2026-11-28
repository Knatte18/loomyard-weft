```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `loomrecipe.NeedsStoredRecord`: correct for every case run.
  - jacquard: Preflight, then Record-Seed, no record row → true.
  - tapestry: DiscussionWrite comes before RecordSeed, so it returns false at the record row.
  - darn and pawl have RecordWrite, and motif has DiscussionWrite → false.
  - raddle → false.
  - `""` reads as tapestry → false.
  - `"nope"` → embedded-source error.
  - Every recipe `childRecipeSupported` admits is in `embeddedRecipes` (names.go:117-128), so batten never gets a spurious probe error.
- `loomrecipe.NoStoredRecordRefusal("t1")`: correct; it fills `shedrun.RecipeJacquard`.
- `entryRecordRow`: correct for every case run.
  - darn → `RecordWrite` → `Record-Write`, true.
  - jacquard → `RecordSeed` → `Record-Seed`, true.
  - tapestry and motif → `DiscussionWrite` → `""`, false.
  - pawl → `RecordWrite` → `Record-Write`, true, the same as the old `rowWritten`.
  - unknown → error; the `decisionVerb` path wraps it as "read the run's recipe … retry".
- `recordWritePending(cur, "Record-Seed")`: correct.
  - `""` → true; Preflight → true; Record-Seed → true; Drift-Baseline and Plan-Write → false.
  - In the jacquard recipe only Preflight comes before Record-Seed (contracts/recipes/jacquard-recipe.yaml:104-113), so the closed set is right.
  - For darn the result is unchanged, since `recordRow` is Record-Write.
- `checkDarnRecord` and `missingRecordRefusal` with `recordRow` threaded through: correct.
  - Each branch (no status, pending, past with HEAD copy, past without, uncommitted pending, uncommitted past) names `recordRow` in the start, resume, goto and uncommitted-goto texts.
  - Restore and differs ignore `recordRow`, which is right.
- `decisionVerb` and `decisionReplaceVerb` reading `recordRow`: correct. The error text changed from "darn run's" to "run's", and no error is swallowed.
- `refuseMissingStoredRecord`: these cases are correct.
  - Status file exists → `Stat` nil → returns nil, so the check passes.
  - Status absent → `ErrNotExist` → continues.
  - EACCES → raw `PathError` returned at `bootstrapStageSeed`.
  - Tapestry seed → `needs` false → nil.
  - Jacquard seed with the entry discussed and the file present → found → nil.
  - Jacquard seed with the entry undiscussed, or flagged with no file → refusal.
- The same function on an absent board entry: `DecisionRecord` returns found=false, so it refuses. Batten passes an absent entry. See finding 2.
- The same function when board open or `DecisionRecord` fails: the error is wrapped but names no retry. See finding 1.
- State a refused start leaves behind: correct.
  - It runs after `WriteSeed`. A jacquard refusal only happens over an existing jacquard seed, which `WriteSeed` leaves byte-identical, so nothing new is written.
  - A fresh pair has no seed, so it resolves to tapestry and never refuses.
  - No status file, usage record or pins are written, and nothing is committed.
  - Only a legacy origin record write can precede it, and the next start commits that.
- The step caller: correct. The refusal maps to `KindUnseeded`, which the driver handles exactly as `KindBootstrap` (sheddriver/driverules.go:232, 343), so it causes no wrong retry.
- The way forward from a refused first start, walked command by command:
  - Other-pair case: `rm` the seed, then `lym shed seed self --recipe tapestry --driver &lt;recorded&gt; --param parent=&lt;recorded&gt;`, then `lym loom start`. The bootstrap reads that seed, `WriteSeed` is idempotent, `NeedsStoredRecord(tapestry)` is false, and the run seeds. Correct.
  - Batten-pair case: `lym batten cancel &lt;slug&gt; --remove` (batten's own status exists), then the upsert, then the release, then `lym batten run`. The guard sees tapestry, which does not need a record. Correct.
- `entryRecordStored`: correct. Undiscussed → false; discussed with a file → true; discussed without a file → false; stat EACCES → error.
- `readStoredRecordStartRefusal`: correct.
  - `ReadTasks` error → error, which the guard wraps with `probeRefusal`.
  - Absent slug → nil.
  - Project → pawl → not needed → nil.
  - Unsupported recipe → nil.
  - Jacquard: refused with no stored record, passes with one.
  - Empty recipe under a jacquard default → refused.
- `storedRecordStartRefusal`: correct. Its upsert JSON is single-quoted, so it pastes as typed.
- `startGuard.refuse` StoredRecord branch: correct.
  - With `!found` it runs after Unreleased and Raddle and before the dirty-source and left-parts checks.
  - A `startRefusal` is returned as it stands; any other error gets `probeRefusal`.
  - A resume (found) skips it.
  - Worktree-Create with found=true skips it, which matches D5's "no status file". The child's first loom start then judges it.
  - A done run never reaches the guard as `!found` for jacquard: `ClearsMotifRun` is raddle-only, so it gets `doneSlugRefusal`.
- `raddleRefusal` → `startRefusal` rename and the `entryRecordStored` extraction: behaviour is unchanged.

**Findings**

1. **LOW, consistency.** `internal/loomcli/sharedbootstrap.go:284-290`: a failed board open or failed `DecisionRecord` read in `refuseMissingStoredRecord` returns `loom: open the board …: %w` or `loom: read the entry's stored decision record: %w`. Neither names a retry or way forward. Batten's equivalent probe failure does, through `probeRefusal` (internal/battencli/startguard.go:413, 546-548). Evidence: sharedbootstrap.go:285-290.
2. **NIT, consistency.** `internal/loomcli/sharedbootstrap.go:288-295`: loom start refuses a slug the board lacks, because `DecisionRecord` gives found=false for an absent entry (boardengine/decision.go:112-116). Batten's `readStoredRecordStartRefusal` passes an absent entry (startguard.go:260-263). The outcome is not wrong, since Record-Seed would be Stuck anyway, but the two sites disagree and nothing documents the difference. Evidence: decision.go:113-115 and startguard.go:261-262.
3. **NIT, design.** `internal/loomcli/sharedbootstrap.go:309`: the seed path goes into `"rm %s"` unquoted. A worktree path with a space splits into two `rm` operands. `disagreeingSeedRefusal` already has the same gap (sharedbootstrap.go:267). Evidence: sharedbootstrap.go:309-313.

**Tool calls**

1. Read `parseEmbeddedRecipe` and `embeddedRecipeSource` in internal/loomrecipe/names.go, and grepped for `RecipeOf`. My context lacked which recipe names parse, which decides whether batten's probe can error.
2. Read the `embeddedRecipes` map in names.go:117-128. My context lacked the full embedded set.
3. Tried to find the jacquard recipe file under internal/loomrecipe/recipes/. The path was wrong and the call returned nothing.
4. Read the jacquard recipe's row order in contracts/recipes/jacquard-recipe.yaml. My context lacked which rows come before Record-Seed, which `recordWritePending` depends on.
5. Grepped for consumers of `KindUnseeded`. My context lacked what a step refused at the seed stage leads to.
6. Read internal/sheddriver/driverules.go:220-250 and 335-355. My context lacked how the driver handles `KindUnseeded`.
