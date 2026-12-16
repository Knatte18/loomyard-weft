```yaml
lens: fix-proposal
outcome: reported
```

**Task:** challenge the review proposals the fix carried out (F1–F3, F5–F11), looking for concrete cases where a proposal is wrong or breaks something.

**Findings**

1. **MEDIUM — F1 suffix rule** (`internal/fabricengine/cleanuporiginonly.go`, `runNeed`, the `if !running` loop)
   - **Problem:** `strings.HasSuffix(warpBranch, run)` has no boundary, and it applies even when origin's ledger holds the branch's own slug.
   - **Case:** a run `cleanup` is standing, and origin holds `fabric-cleanup-weft`, left over from entry `fabric-cleanup`, which is done or gone from the ledger. The branch is silently left out: no entry, no skip, no reason.
   - **Effect:** the leftover the goal asks to list stays hidden for as long as the shorter-named run stands. The same happens to any hyphenated or longer slug ending in a standing slug.
   - **Partial narrowing:** applying the loop only when `!held`, not `!running`, fixes the case where the branch's own entry is still in the ledger. It still catches the `bob-adopted` test case.
   - **Source:** the suffix rule in `PATTERN-pair-remote.md:228` is stated for archive tags.

2. **LOW — F1 residual** (same function and `OriginOnlyBranches`)
   - **Problem:** the suffix rule covers only standing runs, not ownership.
   - **Case:** another machine's prefix has no `/` (say `bob-`), and it owns entry `left`, whose status is not a run status. The slug reads as `bob-left`, which the ledger does not hold. The owner is then empty, so the branch is listed and `--apply` deletes it.
   - **Effect:** the goal's "no run another machine owns" is not met for this spelling. The tip is archived, under `archive/bob-left/`.

3. **LOW — F9** (`held && !heldLocally`)
   - **Case:** another machine adds an entry, finishes it and removes its pair, leaving the origin branch, and this machine has not pulled the board since. The branch is omitted with no entry and no `origin_only_skipped_reason`.
   - **Effect:** this is the #471 leftover on a machine whose board lags, and the output gives the operator no hint to pull. The `lym fabric cleanup` help text in `fabric.go` does not mention this omission or the suffix one. `doc.go` and the `Cleanup` comment mention only the local-board one, as "cannot be told".

4. **LOW — F2** (`len(runs.ledger) == 0` returns an error)
   - **Case:** a hub whose board has no board file yet, which is the state the `hubforge` fixture starts in, as the new test step shows. Its pairs were made by hand with `lym fabric add`.
   - **Effect:** every `cleanup --remote` there skips all origin-only branches until some board entry is written. The reason names the missing file but no way forward. This is fail-safe.

I built no breaking case for F3, F5, F6, F7, F8, F10 or F11. A grep found no code outside the verb that reads the new `Skipped` entries.

**Tool calls**
- One grep for consumers of `Cleanup`, its entries and `skipped` outside `fabriccore` and `fabriclayout`. My context showed only the CLI handler.

I created no throwaway repositories.
