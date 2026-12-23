```yaml
lens: code-scope
outcome: reported
```

Task: as the code-scope lens, trace the diff to the decisions that ask for it.

## Changes to decisions

There is no plan, so the decision record is the key.

**Decisions**
- G1: the three tier2 flows assert what D4 adds.
- G2: the tables over fakes hold only rows that guard a risk.
- G3: one tier0 table covers `settleClaim`.
- G4: removal calls the topology directly, and `pairRemover` and `recordingRemover` are gone.
- G5: the `loom-landing.md` row, the `no-fake-other-modules.md` outcome and the `docs/research/README.md` entry are updated.
- G6: the tier1 and tier2 figures are stated.
- G7: no production symbol is added.
- A1 (added): approved, and the part waits for the fault study.
- A2 (added): ten parts, with T1 and T2 as one.
- A3 (added): the measurement calls, D2 with the fifth risk, refusals judged once per verb, and kept rows named.

| Change | Traces to |
|---|---|
| Flow additions in `teardown_integration_test.go`: claim done, ledger entry, account row, record deleted or kept, live strand, held locks, owed landing, loop mark | G1 |
| Owed landing driven through `Run`, `RemovePair` and `EndForCancel`; gone-worktree step with `DropRunRecord` and the kept claim | A3, and G1 |
| `7251e5dc3`, the plain ledger entry | Forced by G1 |
| Trimmed tables: `teardown_test.go`, `cancel_test.go`, `sessiondown_test.go`, `originseams_test.go`, `skip_test.go`, `runread_test.go`, `followup_test.go`, `claim_test.go` (`TestClaimReads`), `awaitrunlock_integration_test.go` | G2, A3 |
| `TestClearWorktreeSandbox` trimmed to two rows (not on D4's lists) | G2; named in the description with its risk |
| Deleted tests and files: archive, atquestion, inflight, probequiet, removalseams, removethrough, runmail, `TestReadRun_ListingAndCache`, `TestLiveStrandGUIDs`, `TestCloseOpenPullRequest`, the account-row test, both old claim tests | G2, all on D4's "Goes" list |
| `TestSettleClaim`, 13 rows | G3 |
| `removal.go` | G4 |
| `export_test.go`, `export_integration_test.go`, `teardown_helper_test.go` trims | Forced by G2 |
| Three docs edits, including the `closeRecordingAPI` and in-flight rows | G5; the extra rows are forced by G2 |
| `summary.md` figures and kept-row list | G6, A3 |

**Decisions to changes**
- G1 to G5 and G7 are built. The diff adds no new top-level production function.
- A2 is built: T1 and T2 land together.
- A1 asks for no code.
- G6 is built, with finding 2 below.
- A3 is built, except for finding 1.
- No change traces to nothing. Every kept row I could place outside D4's list is named in the description.

## Findings

1. **LOW, `scope`**, `internal/pairteardown/originseams_test.go:100-119`
   - **Summary:** A refusal was dropped from the origin seam's `Teardown` with no kept test of it through that verb, and the description does not say so.
   - **What A3 asks:** "before deleting a test of a refusal, name the kept test that drives the same refusal through the same verb", and otherwise to add a row or assertion to an existing flow.
   - **Evidence:**
     - The base file's subtest "A held teardown or records write lock comes back as the busy flag on a lock" (`originseams_test.go:199` at `50dcbeaf6`) is gone.
     - The mapping it held is at `internal/pairteardown/originseams.go:203-205`.
     - A search for `BusyOnLock` finds one test, `internal/fabriccore/originended_test.go:58`. It feeds the report in by hand and never runs the mapping.
     - The kept busy row drives only the driver lock.
   - **Effect:** If the mapping broke, a held lock would come back as an error instead of a busy report. The pair would still stand, hence LOW.
   - **Fix:** Add a row with `removeErr: fabricengine.ErrPairBusy` that wants `BusyOnLock` to the existing table.

2. **NIT, `scope`**, `_lym/landing/summary.md` (figures table)
   - **Summary:** The tier1 "after" figure is not from the final committed tree.
   - **What A3 asks:** The after runs are made "again on the committed tree".
   - **Evidence:**
     - The stated 1875 comes from before `7251e5dc3`, as the description itself says.
     - The gate report's newest tier1 row for the package reads 1876 git calls, measured 17:03:05, after that commit (17:01:53).
   - **Effect:** Both are below the 1906 before the change, so D12's bound holds either way.
   - **Fix:** State the 1876 run and drop the caveat, once its `measured` time is matched to a whole-package run's `start`.

Outside my lens, for the handler: `docs/research/test-cut-fault-study.md` still reads "open; nothing has yet acted on the study", though this part applies its two additions to D2. `PATTERN-research-preamble` asks a change that acts on a study to update its preamble and index entry.

## Tool calls

1. Decision record, `summary.md`, diff stat and the rubric's scope rule: compaction had left only a paraphrase of the goal and added entries.
2. Non-test hunks, commit messages and test functions at both ends: I needed the exact hunks to group them.
3. The rest of that saved output, plus `PATTERN-research-preamble` and the head of the fault study: call 2 was cut to a preview.
4. Test and row names at HEAD: to check kept rows against D4's list.
5. Old row names, `BusyOnLock` uses and the new `originseams_test.go` table: to check the once-per-verb rule for dropped refusals.

I created no throwaway repository.
