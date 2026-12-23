```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected set of the diff, from outside the changed lines.

**List: per change, the set found**

| Change | Set found | Covered? |
|---|---|---|
| `namedConfigKeys` moved out of `configChangeNotice` | sole caller `finalize.go`; `configChangeNotice` callers in `finalize.go` and `finalize_mergedbeam.go`; `TestFinalize_OverRealHub`'s notice steps | yes |
| `finalize.go` shortened | ratchet entry in `cmd/lym/filelength_test.go:39` is 1406, `wc -l` gives 1406 | yes |
| Removed tests and helpers | searched `internal`, `cmd`, `docs`, `pattern`, `contracts`. The only leftovers are dated benchmark lines in `docs/benchmarks/test-redundancy.md:1307-1312`, a snapshot. Other hits are unrelated symbols of the same name | yes |
| Removed describe tests, stencil fixture and beam commits | `loom-landing.md` rows 104–106, `no-fake-other-modules.md`, both README entries | yes |
| Removed PR-Review wait closures | `loom-landing.md:103` | **no**, finding 1 |
| Session table replaced by one flow | `session-start-stop` still used by two packages; `session-ends` has lost its last consumer | **no**, finding 2 |
| Shared fixture fields (`commitRecorder.err`, `headErr`, `ffErr`, `order`, `dirtyErr` and others) | each still has a setter in a test | yes |
| `test-cut-fault-study.md` outcome and its README copy | same wording in both | yes |
| PATTERN.md and `pattern/` | none names a changed test or the removed inline key list; the diff changes no rule | yes |
| Stencils and message formats | none changed | n/a |
| `Loosened-Check:` trailers | every deleted top-level test has one; two reasons are wrong and none is a measurement | **partly**, findings 3 and 4 |

**Findings**

1. **LOW, `consistency`**, `docs/research/no-fake-other-modules/loom-landing.md:103`
   - Summary: this change removes the row's remaining closures from `prreview_wait_test.go`, but the row still lists that file.
   - Evidence: at the base, `prreview_wait_test.go` held `PauseCovered`, `VerifyWaitMark` and `RecordChanges`. At HEAD it holds none of the row's eight closures. `VerifyWaitMark` is in no `landingshed` test any more, and `MailAgent`, `PauseCovered` and `RecordChanges` stand only in `prreview_test.go`.
   - The board entry says a stand-in row this part empties "is updated here".
   - Fix: drop `VerifyWaitMark` from the row and name `prreview_test.go` in place of `prreview_wait_test.go`. Reword the "Done for `prreview_wait_test.go`'s `MailAgent`" note to match.
   - The row's `ShedStatus`, `CodeReviewOff` and `parentalign_test.go` were already stale at the base.

2. **LOW, `decision`**, `internal/testkit/tmuxrec/scenarios_test.go:131`
   - Summary: the change removes the last consumer of the `session-ends` recording, and leaves its scenario and `testdata/session-ends.json` in place.
   - Evidence: at the base, the only consumer was `internal/landingshed/prreview_session_test.go:36` (`recordingEnds = "session-ends"`). At HEAD only the kit's own scenario table names it.
   - The code-quality rule says to delete the code a change leaves unused. The change description states the leftover openly, and the board entry limits the part to `internal/landingshed`.
   - Fix: leave it in place and defer the removal to the run's parent.

3. **LOW, `consistency`**, commit `1cf6797484c0ccc278a4e5d611834fdcf30ba7e1`, two trailers
   - Summary: two `Loosened-Check:` reasons do not describe what the removed test checked.
   - `TestDescribeReportGate — removed — a description's findings are covered where they are parsed`: `describeReportGate` judges the reviewer's report, not the description. It requires the first line to be a verdict line (`describereview.go:139-152`). My search for the gate and its verdict lines found no test that names them.
   - `TestLoadConfig_NotInitialized — removed — the refusal is the config loader's own`: `landingshed.LoadConfig` replaces the loader's text with its own message and way forward (`config.go`, the `not initialized` branch).
   - Fix: a commit cannot be amended here, so give the true reasons in the change description.

4. **MEDIUM, `decision`**, `Loosened-Check:` trailers of both commits
   - Summary: no trailer names a measured cause. Each gives a judgement, such as "wording guards no risk" or "a config accessor guards no risk".
   - Evidence: the full messages of `3553e675036b96856511c112a4823f1708224ebd` and `1cf6797484c0ccc278a4e5d611834fdcf30ba7e1`.
   - The record asks for these removals, and I know of no figure that names their cause.
   - Fix, per the rubric: leave the removals in place and defer to the run's parent.

**Tool calls (4 of 6)**
- Removed names against the tree, `pattern/` mentions and the ratchet: my context had only a partial leftover search.
- Files holding each documented stand-in, the docs diff, recording users and full commit messages: my context had no per-file placement.
- The same names at the base, users of the `tmuxrec` functions and the `session-ends` scenario: needed to separate what this change emptied from older staleness.
- Setters of shared fixture fields and tests of the report gate: neither was in my context.

I created no throwaway repository.
