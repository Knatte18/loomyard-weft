```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and branch on concrete input.

**List: function or branch, case run, result**

1. `verifytree.RecordUnrunTests`
   - An empty `logPath`, with or without an existing record: the record is removed and a missing file is tolerated. Correct.
   - A log with 1 or more unrun lines: lines are deduplicated, `MkdirAll` runs, the file is replaced. Correct.
   - A log with no such line: the record is removed. Correct for scope `own`, wrong for calls that never report (finding 2).
   - An unreadable log: a wrapped error, and the old record stays. The error is reported, but see finding 3.
2. `verifytree.ReadUnrunTests`: absent file gives `""`, whitespace-only gives `""`, other read errors are returned. Correct.
3. `NewVerifyGate`
   - Empty tree-scoped command: clears the record. Correct.
   - `StatusPassed` with `recordsUnrun`: records. Correct.
   - `StatusSkipped`: leaves the record. Correct for an unchanged list, but see finding 3.
   - `recordsUnrun` false on the guard pass: a pass that ran a listed test leaves it listed. **Wrong** (finding 1).
   - The failed-tests-alone run: a pass goes on to the full command, which records. Correct.
4. `weaverengine.passedVerify`
   - `StatusPassed`: replaces the record. `StatusSkipped`: leaves it. The mechanics match the comment.
   - `RecordUnrunTests` fails: a wrapped error (finding 3).
5. `verifyOnce`
   - First run passes, or the rerun passes with no budget findings: records. Correct.
   - The rerun passes but the first run had budget findings: the pass is dropped and nothing is recorded. Correct, since the verify must run again.
   - The parent merge moves the tree and the second `verifyOnce` passes: records from the merged tree's log, and flaky identities are kept. Correct.
6. `describeTable`
   - Same call order, error returns and field values as the old closure. Correct.
   - No record gives `UnrunTests` `""`. A record read error refuses the row. Correct.
7. `landingshed.DescribeTable`: `UnrunTests` `""` renders `none`, and a multi-line value renders verbatim. Correct.
8. `ReadRubric` and `reviewRubricNotes` without the note: no path still needs the marker, and `env.VerifyDir` `""` is no longer special. Correct.

**Findings**

1. **MEDIUM, `design`, `internal/shedrecipe/entries_gatefixer.go:190-191`** (the diff reaches it through `internal/loomcli/describewiring.go:46`)
   - **Summary:** the list given to Describe names a test that a later verify call ran. The guard pass runs after the verify gate passes, but it is built with `recordsUnrun` false, so it never takes the tests it ran off the record. The Goal says "a test a later verify call ran is not on it."
   - **This branch shows it:**
     - `.lym/verify/verify-1.log:20853` (`darn-write`, 18:53) names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as not run.
     - `.lym/verify/verify-2.log:145` (`darn-guards`, 18:54, same tree `68579d0e…` in `verified-tree.yaml`) shows it passing.
     - `.lym/verify/unrun-tests.txt` still lists it.
     - The test carries `//lym:only darn-guards finalize` (`cmd/lym/filelength_test.go:101`), so any darn run that edits such a guard test hits this.
   - **Effect:** if no fix round follows, Describe tells the reader that a test which passed was not run.
   - **Fix direction:** on a guard pass, remove from the record the tests its log shows as run. Do not replace the record: the guard call prints no unrun lines, so a replace would drop tests that are still unrun. The comment at line 190 states the old reasoning and changes with it.

2. **MEDIUM, `design`, `internal/weaverengine/verify.go:216-225`**
   - **Summary:** Weaver's pass clears tests that are still unrun, because its call never reports any.
   - **Evidence:** `unrunEditedTestLines` returns nil unless `sc.changesRead` (`internal/gatecli/cardtiers.go:171-174`), which is set only for a `--card` scope or a key of scope `own`. The `weave` key has scope `all` or `diff` (`internal/gateslot/template.yaml:54`, `internal/langtable/languages.yaml:224`). An empty result there means "not reported", not "none unrun".
   - **Case:** the record lists a tier2 `TestLate`. A rework runs Weave with a `weave` key of tier 0, which passes without running `TestLate`. `passedVerify` removes the record. If the review then needs no fix round, Describe is told `none` and the landed description omits a changed test nobody ran.
   - **Limits:** the old behaviour, a list that could be stale, was wrong too. The change description discloses the empty list, and the stencil warns about `none`. But the Goal asks that the description name these tests, and this path loses information the record held.
   - **Fix direction:** have the call report its unrun changed tests for this key too, or remove only the tests the pass ran.

3. **LOW, `design`, `internal/weaverengine/verify.go:219-224`**
   - **Summary:** a failed record write leaves a stale list that a resume never repairs.
   - **Case:** `verifytree.Verify` writes the verified-tree entry before it returns `StatusPassed` (`runAndRecord`, `internal/verifytree/verify.go`). If `RecordUnrunTests` then fails, the row errors. On resume the same tree gives `StatusSkipped`, `passedVerify` leaves the record alone, and Describe reads the earlier call's list as current.
   - **Fix direction:** drop the pass through `deps.dropPass()` when recording fails, as the budget path already does. `NewVerifyGate` has the same gap from before this diff.

One item outside my lens: in `internal/weaverengine/run_test.go:885`, the scripted pass has an empty `Log`. The test would therefore still pass if `passedVerify` ignored the log and always cleared the record.

**Tool calls (4)**
1. Searched `verify-1.log`, `verify-2.log` and `filelength_test.go` for the listed test. My earlier search was cut off before it reached `verify-2.log`.
2. Read `Verify` and `runAndRecord` in `internal/verifytree/verify.go`. The earlier read stopped before these functions, and I needed the order of the pass write.
3. Read the callers of `runVerify` and `resolveGuardsGate`, one hop beyond what I had, to confirm when the guard pass runs.
4. Read the hub's `gate.yaml` key scopes, which were not in context, to confirm which keys report unrun tests.

No throwaway repository was created.
