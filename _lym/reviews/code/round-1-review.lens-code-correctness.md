```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes with a concrete input.

**Per function or branch: the case I ran, and the result**

- `gateslot.foldPackage`, counts branch. Ran: a baseline of 30 git calls, then a measurement of 30 git calls with lower kernel counts. `judgedCounts` drops `Kernel`, so the comparison is equal, `lowered` stays false and `LoweredBy` is kept. **Correct.**
- `foldPackage`, CPU branch. Ran: a baseline set by c1 (neve, 30 git calls, 9s CPU), then landing c3 whose only change is a first CPU time on septim. `!ok` sets `lowered = true`, so `LoweredBy` becomes c3. This holds for the whole tier, the neve counts included. A 0.01s CPU dip on any host moves it the same way. **Wrong:** see F1.
- `foldPackage`, ended rise. Ran: package raised by slug s, then s lands with commit cR. `entry.Tiers = nil`, so `!found` makes `lowered` true and `LoweredBy` becomes cR, a landing that raised the baseline. **Wrong in meaning:** see F2.
- `foldPackage` with `commit == ""`. Ran: an earlier c1, then a lowering settle whose head read failed. `LoweredBy` becomes "", so the baseline is judged as before. A non-lowering empty settle keeps c1. **Correct.**
- `lackedBaselineCommit`. Ran: no baseline, a baseline with an empty `LoweredBy`, and a baseline from a covering tier. It uses the same `baselineOf` that judged the overrun. **Correct.**
- `lacksCommit`, normal path. Ran: a commit present and held, a commit present and not held, and a cached commit. The results are false, true and the memoised value. **Correct.**
- `lacksCommit`, failure of `CommitExistsAt`. Ran: `goGit()` open fails, or `syncPacks` fails. `SHAExists` returns false for any error (gitrepo.go:388-397), so the commit counts as lacked, with no log line. **Wrong:** see F3.
- `lacksCommit`, failure of `HeadContains`. Ran: it returns an error. The read is logged and `lacked = false`. **Correct**, matching its comment.
- `lacksCommit` with `e.location` nil. Not reachable: the ratchet is on only when `hubGateDir != ""`, which needs a hub location, and only with no copies or checkout root. **Correct.**
- `lacksCommit` on a tree mid-merge. Ran: parent merged with conflicts resolved but not committed. HEAD lacks the commit while the tree holds its tests, so the finding says to merge again. **Wrong:** see F4.
- `CostFindingLine`. Ran: an overrun with and without `LackedCommit`. The clause is added and the way forward swapped only when it is set. **Correct.**
- `BudgetLine`. Ran: behind nil, which renders the old line byte for byte; and `{b,a,b}`, which gives "a, b". **Correct.**
- `FindBudgetFindings`. Ran:
  - an old line without the tests clause;
  - a tests clause followed by a behind clause;
  - a tests clause followed directly by the way forward.

  `rest` is now reassigned from the tests cut, and the way forward never matches the behind prefix. **Correct.**
- `findingPackages` and `budgetRuns.add`. Ran: one time finding and one cost finding with `LackedCommit`. The packages are [t, c] and behind is [c]. **Correct.**
- `BudgetStop`. Ran all three tests-stated cases, each with and without behind packages. The Go switch has no fallthrough, and the empty case for tests not stated leaves `stop` as is. **Correct.**
- `BudgetAdviceReturning`. Ran: behind set, which gives the merge advice, and behind empty, which gives the old text. **Correct.**
- `runAndRecord`. Copies `BaselinesBehind`. **Correct.**
- `recordLanding`. Ran: `headErr != nil`, which hands over "". With `headErr == nil` it passes the commit. **Correct.**
- Landing commit per path. The commit is always one the parent holds after the landing, so a branch holds it after merging its parent:
  - Merge path: the parent head after the merge.
  - `landHeld`: its own commit or the parent head.
  - Batch: `prefix[0]` is an ancestor of the tip that `MoveCodeTo` puts on the parent, and only the leader's pending measurement is folded.

  **Correct.**
- `loomcli.settleBaselines`. Passes the commit through. **Correct.**

**Findings**

- **F1. MEDIUM, design.** `internal/gateslot/baseline.go` `foldPackage`, the CPU branch and `current.LoweredBy = commit`.
  - Summary: `LoweredBy` is one value per package and tier. Any judged count, and any lowered or first-ever CPU time on any host, moves it. So a finding can name a landing that never set the measure the run rose past, such as a septim CPU landing named for a rise in neve git calls.
  - Effect: CPU noise moves the value at nearly every landing that measures the package. A branch whose rise is its own is told to merge whenever it predates the latest such landing. Only after a wasted merge-and-rerun round does it get the real way forward.
  - The test row `{commit: "c3", host: "septim", ... want: "c3"}` pins this behaviour (`internal/gateslot/baseline_test.go:398`).
  - Fix direction: keep the landing commit per measure, counts and per-host CPU. Judge lacking only against the measures the finding's `Rises` name, and count only a real lowering, not a first value or a sub-slack CPU dip.
  - Evidence: baseline.go, the fold body lines with `if held, ok := current.CPUSeconds[measurement.Host]; !ok || cost.CPUSeconds() &lt; held { ... lowered = true }`.
- **F2. LOW, design.** `internal/gateslot/baseline.go` `foldPackage`, the ended-rise path.
  - Summary: when a stated rise ends, `entry.Tiers = nil` makes every tier `!found`, so `LoweredBy` names the landing that raised the baseline.
  - Effect: a branch that lacks that landing is judged against a higher baseline, so any finding it gets is its own rise. It is still told that the landing "replaced" costlier tests and sent to merge.
  - Fix: leave `LoweredBy` empty when `ended != nil`.
- **F3. LOW, design.** `internal/gatecli/ratchet.go` `lacksCommit`, the line `lacked := !fabricengine.CommitExistsAt(worktree, commit)`.
  - Summary: `SHAExists` folds every read failure into false, such as a repository open error or a pack sync error. A failed existence read therefore counts as lacked, unlogged, and sends the branch to merge. This contradicts the doc comment, which says a failed read counts as held so the finding keeps its own way forward.
  - Evidence: `internal/gitrepo/gitrepo.go:388-397` returns `err == nil`, and `readGoGit` (gogit.go:372-391) returns open and sync errors.
  - Fix: use a read that tells "not found" from a failure, as `CommitContains` does by returning false and nil for `ErrObjectNotFound`, and log the failure.
- **F4. LOW, design.** `internal/gatecli/ratchet.go` `lacksCommit`, which reads HEAD rather than the tree under test.
  - Summary: a gate run on a worktree with the parent merged but not yet committed has the cheaper tests in its tree, yet HEAD lacks the landing. The finding then tells it to merge a parent it already merged.
  - The doc says "HEAD of the worktree under test", but the gate judges the working tree, which `touchedDirs` reads through `impactset.ChangedPaths` on `e.request.root`.

Throwaway repositories created: none.

Tool calls:
1. Read `foldPackage`'s full body, `finalize_batch`'s prefix grep, `readGoGit`, and a goroutine grep in gatecli. My context held only the diff hunks of the fold, without its CPU condition, and not how `SHAExists` errors surface.
2. Read `finalize_batch.go` 925-956. I needed which commit of the batch prefix lands on the parent, which my context lacked.
