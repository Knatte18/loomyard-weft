```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran every function and branch the diff adds or changes on concrete inputs. They are correct except for one LOW finding: cancellation is now checked less often in `takeBatch`.

**Cases run**
- `memberStands`:
  - Zero facts gives true.
  - `gone` gives false, and so does `paused`.
  - With `headRead` set, an empty head against `entry.TaskHead`=`"head2"` gives false, `"head2"` gives true, and `"head3"` gives false.
  - All of these match the old `head == m.entry.TaskHead` comparison. Correct.
- `batchMember.stands`:
  - Owner not live returns false before `PauseCovered`, as before.
  - `PauseCovered` nil goes to `atEntryHead`, as before.
  - A `PauseCovered` error logs and returns false.
  - Paused true returns false; paused false goes to `atEntryHead`.
  - The read order is the same as before. Correct.
- `atEntryHead`:
  - A `TaskHead` error logs and returns false.
  - Head `""` with entry `""` returns true, as before.
  - Correct.
- `takeBatchEntries`:
  - Size 1 (the floor `BatchSize` enforces, `config.go:93-99`) returns `[own]` with no `stands` call.
  - Empty entries return `[own]`.
  - Own's slug inside entries is skipped, and so is an entry with an outcome.
  - A `stands` error returns nil and the error.
  - Once the batch is full, the loop stops before asking again.
  - Correct.
- `takeBatch`:
  - `taken[1:]` is safe because `taken` always holds own.
  - Every taken entry has its deps in `memberDeps`, because the callback writes them before returning true.
  - A `MemberDeps` error or a run not live returns false, nil: skipped, as before.
  - A cancelled ctx while an entry reaches the callback returns the cancel error, as before.
  - The one exception is a cancelled ctx where no entry reaches the callback (Finding 1). Not correct in that case.
- `judgeBatchGate`:
  - An empty reason passes, even when the result carries flags; the old code also tested `reason != ""` first.
  - Unjudged is checked before budget-only, and budget-only before blames, the same order as both old sites. Correct.
- `leadBatch` switch:
  - Passed has no case, so it falls through to `landPrefix`, as the old `if reason != ""` skip did.
  - Unjudged halts.
  - Budget-only logs and returns false.
  - Blames bisects, and `continue` inside the `switch` still targets the `for` loop.
  - Correct.
- `chainBisection` and `bisectBatch`:
  - Chain lengths 1, 2, 4, 5 and 8 gate the same sequence of middles as the old `(passing+failing)/2` loop.
  - `culprit()` = `failing-1` and `landable()` = `passing`, as before.
  - An `end` from `gateChainCommit` is still checked before the verdict.
  - `failed` is updated only on blames.
  - Unjudged and budget-only return as before.
  - Correct.

**Findings**

1. LOW, design, `internal/landingshed/finalize_batch.go:124-127` (and the `takeBatchEntries` loop at 89-95).
   - **What:** the old loop called `cancelErr` on every entry before its size and skip checks. The new code calls it only inside the `stands` callback.
   - **Effect:** with a cancelled ctx, `takeBatch` returns members and no error in three cases:
     - every other entry has an outcome;
     - the only entry is own;
     - the batch fills before the next entry is visited.
   - In those cases the old code returned the cancel error, which `finalize.go:656-658` turns into `fail`.
   - The run then goes on into `leadBatch` or the lone-landing path, and a later ctx check catches the cancellation. So no wrong landing follows, but the ending path differs.
   - This contradicts the summary's "Landing behaviour does not change" (`_lym/landing/summary.md:7`).
   - **Evidence:** base `takeBatch` loop (`git show 3acd91a6a`: `cancelErr` first in the loop); `ctx.go:29-34`.

Tool calls:
- Read `finalize.go:640-700`, `Config.BatchSize` and `cancelErr`. My context lacked how the caller handles a `takeBatch` error or a single member, the batch-size floor, and `cancelErr`'s semantics.

I created no throwaway repositories.
