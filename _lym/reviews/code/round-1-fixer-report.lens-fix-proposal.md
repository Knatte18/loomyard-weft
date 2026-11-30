```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's `fix` proposals that the fixer carried out.

**Findings**

1. **LOW**: `internal/fabricengine/recordsreads.go`, the wrap in `pairRecordsTip` (F7 as proposed).
   - **Summary:** `ErrRecordsTipUnreadable` now covers a case its own doc excludes, and the Stuck it leads to names a way forward that does not fit that case.
   - **Stale doc:** the sentinel's doc still reads "The branch is absent where the read looks, or origin cannot be asked or fetched from."
   - **When the new branch fires:** `pairTaskBranchLocal` (`pairbranch.go:82-120`) errors only when a local git call fails: `worktreeBranchAt` → `List`, or `localBranchExists`. The branch may well exist in that case, and origin was never asked.
   - **Misleading way forward:** `takeSnapshots` then says the tip "cannot be read, locally or at origin" and sends the operator to `lym fabric pull` in the prime. A pull does not repair a failing worktree listing. The underlying error is still in the reason text.
   - **Possible change:** at minimum, add the failed local lookup to the sentinel's doc.

2. **LOW** (narrow edge, reachability not verified): `internal/loomshed/aheadcheck.go`, `startOver`'s new order (F1 as proposed).
   - **Summary:** if the run's board entry is gone while a verdict record stands, every later `Call` now fails.
   - **Mechanism:** `Store.SetAheadOf` refuses an absent entry even for a nil list (`store.go:838-841`, "task not found"). The clear now comes before `removeRecord`, so the record is never removed and each retry hits the same error.
   - **Before the fix:** only the first call errored; the next one found no record and went on.
   - **Why it matters:** `aheadDependencies` otherwise tolerates a missing entry ("A run with no board entry has no dependencies").
   - **Not checked:** whether the board allows removing an entry that a run holds. If it refuses, this is unreachable through board verbs.

**No other breakage found**
- **F2:** only the jacquard recipe (and tapestry through it) has `approve_seam: plan`. The only `on_stuck` edges past `Drift-Await` are the code review ring's, so the wider walk cannot reach the plan ring.
- **F3-F6 and F8-F13:** I could build no failing case.

**Tool calls**
1. Grepped the other recipes' `approve_seam`, `on_stuck` and `on_done` edges. My context held only the jacquard, tapestry and darn routes, and F2 depends on every recipe.
2. Grepped `pairTaskBranchLocal` and `Store.SetAheadOf`. My context held neither body, and F7 and F1 depend on when each errors.
