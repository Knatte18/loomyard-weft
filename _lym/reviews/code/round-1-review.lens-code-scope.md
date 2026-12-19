```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the board entry and looked for goal points that no change builds.

**Decisions** (the board entry's `## Goal` points; the record has no `Added after Discussion` entries):
- **G1:** list every git process that fabricengine and fabriccli start through gitrepo in a tier1 run, grouped by subcommand.
- **G2:** move each read among them onto the in-process reader.
- **G3:** keep writes, merges and pushes as git processes.
- **G4:** batch a write sequence into one process where git allows it.
- **G5 (Done when):** the fabric engine's tier1 git calls in `lym gate report` fall by half from 8,418, with no test dropped.

**Per change:**
- **C1** — `IsAncestor`, `HasUnpushed` and `HasUnpulled` answer in process (`inprocess.go`, `ancestry.go`, `push.go`). Traces to G2.
- **C2** — `ConflictedFiles` and the tracked `Files` listing read from the index (`merge.go`, `treereads.go`). Traces to G2.
- **C3** — `ForEachRef`, `RefTips`, `BranchCheckouts`, `Reflog`, `VerifyCommit` and `HasCommit` answer in process (`refscan.go`, `refscan_inprocess.go`). Traces to G2.
- **C4** — `doc.go`, the `ancestry.go` and `refscan.go` headers, and the method doc comments. Forced by C1–C3.
- **C5** — parity rows, the `merge_integration_test.go` rows, the `gitPaths` and `gitRows` helpers, the nested-directory `writeFile`, and the `pair-sibling` rename. Forced by C1–C3, as tests of the new paths.
- **C6** — the fabricengine rig's `refAt`, `headBranch`, `repoAt`, `syncIsAncestor`, `tip` and `commitFileAt` read through gitrepo. Traces to G5: these were raw gitexec and gitkit calls, not processes started through gitrepo, so they fall outside G2's text. They do count toward the package's tier1 git calls that G5 measures. No finding.
- No commit in the range carries a `Pattern-Departure:` trailer.

**Per decision:**
- **G1:** no change builds it. Neither the diff nor `_lym/landing/summary.md` holds a per-subcommand listing.
- **G2:** C1, C2 and C3 build it in part.
- **G3:** satisfied; no change moves a write.
- **G4:** no change builds it.
- **G5:** C1, C2, C3 and C6 build toward it; the target is not reached.

**Findings**

1. **BLOCKING · scope**
   - **Location:** the diff as a whole; Done when.
   - **Summary:** the Done-when is not met.
     - The newest tier1 figure for `internal/fabricengine` in `lym gate report --slug git-reads-in-process` is `git_calls` 5,422, measured 15:07:40, after HEAD `a9d7915` (15:07:24). The target is at most 4,209, half of 8,418.
     - `summary.md` concedes the target ("That is out of reach") under its Design decisions. No `Added after Discussion` entry and no ruling accepts that.
     - The summary's "before" figures, 7,037 and 3,391, equal the tier2 baselines' `git_calls` in the same report, yet the summary labels them "A tier1 run".
     - No figure separates the fall that the C6 rig change brings from the fall in production code.
   - **Evidence:** `_lym/discussion/decision-record.md` "## Done when"; `_lym/landing/summary.md` "## Figures" and "## Design decisions"; the gate report package_costs rows.
   - **Fix:** move the reads that still run git (see finding 3) and re-measure with `lym gate report`. If halving cannot be reached, defer to the run's parent for a ruling on the Done-when.

2. **MEDIUM · scope**
   - **Location:** `_lym/landing/summary.md` and the diff; G1.
   - **Summary:** the listing of every git process that fabricengine and fabriccli start through gitrepo in a tier1 run, grouped by subcommand, is not delivered anywhere. The summary gives package totals and a few category counts (2,163 child processes, 2,575 from fixture setup, 173 `rev-parse --verify`), but no per-subcommand table.
   - **Evidence:** board entry "## Change", first bullet; `summary.md` "## Figures".
   - **Fix:** add the per-subcommand listing from a tier1 census of the current tree, with each read subcommand marked moved or kept and the reason.

3. **MEDIUM · scope**
   - **Location:** `internal/gitrepo`; G2.
   - **Summary:** the move of reads is incomplete or unaccounted for, as a gap in method rather than any one read.
     - gitrepo still runs read subcommands through `runChecked`: `log` (7 sites), `rev-list` (7), `ls-tree` (5), `cat-file` (5), `rev-parse` (3), `diff`/`diff-tree`, `show` (1) and `merge-base` (2). G2 names rev-parse, cat-file, ls-tree, show, log and merge-base explicitly.
     - Among those still on git, `CountCommits` (rev-list) is called from `destroy.go:708`.
     - The summary justifies only the first-parent walks and the porcelain status. Without the G1 listing, no reader can tell which reads fabric reaches in tier1 that are still left on git.
   - **Evidence:** the subcommand count over `internal/gitrepo/*.go`; `destroy.go:697-716`; `summary.md` "## Design decisions".
   - **Fix:** using the G1 listing, move each remaining read that fabric reaches in tier1, or name in the summary why each one stays on git.

4. **MEDIUM · scope**
   - **Location:** `_lym/landing/summary.md`; G4.
   - **Summary:** no write sequence was batched. The summary states "No write sequence was batched into fewer processes." but gives no case where git does not allow batching and names no sequence it examined.
   - **Evidence:** board entry "## Change", fourth bullet; `summary.md` "## Design decisions", last bullet.
   - **Fix:** batch the write sequences fabric runs back to back where git allows it, such as consecutive `update-ref` calls into one `update-ref --stdin`. Otherwise name each sequence examined and why git cannot batch it.

No tool calls were made, and no throwaway repository was created.
