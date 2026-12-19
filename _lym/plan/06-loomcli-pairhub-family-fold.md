# Card 6 — loomcli-pairhub-family-fold

**Delete:**
- `internal/loomcli#TestPRReviewGateFailureMail`
- `internal/loomcli#TestNoticeSeams_StampTheNoticesTheyPost`

**Create:**
- `plan:internal/loomcli#TestNoticeFamily_OverAPairHub` -> `func TestNoticeFamily_OverAPairHub(t *testing.T)`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomcli#prReviewMailDeps`
- `internal/loomcli#startNoticeOrch`
- `internal/loomcli#postedSubjects`
- `internal/loomcli/doc.go`

**Intent:** Fold the two single-case `tier1` flows over `pairHubRegistration`, `prreview_mail` and `notifystamp`, into one pair-hub family flow, `TestNoticeFamily_OverAPairHub` (D4), so the two share one hub copy and one creel orch.

Both tests set process-global variables with `t.Setenv`, the strand name variable and, in the guard step, `FABRIC_SKIP_GIT` and `FABRIC_SKIP_PUSH`,
so their host cannot be `TestWiring_SeamsReadConfigAndRecordsOverAPairHub`, which calls `t.Parallel()`, nor the serial records family, whose `BOARD_SKIP_GIT=1` would change the board writes the halt notices and the guard step read.
`TestNoticeFamily_OverAPairHub`, in `notifystamp_integration_test.go`, opens with `tiergate.Require(t, 1)`, calls no `t.Parallel()` and names the process-global strand variable it sets.
It copies the pair hub once, starts one orch with `startNoticeOrch` with the PR-review step's extra strand, and runs its steps in order with `t.Run`:
1. the PR-review mail rows, today's `TestPRReviewGateFailureMail` table, whose step body stays in `prreview_mail_integration_test.go` beside `prReviewMailDeps`;
2. the verify-budget notice, which reads no `beam.yaml`, before the autonomy step writes one;
3. the halt notices;
4. last, the guard step that pauses the pair and pushes unchecked with the pair's origin unreachable, since it sets the fabric skip variables and leaves the origin unreachable.
Each notice step compares only the subjects it posted itself, as today.
The header comments of both files and the test's doc comment say they hold one family flow and its steps.

What the steps keep and drop:
- The PR-review rows keep every assertion: a refusal mailed once per head, a cleared mailed head gated and mailed again, and a refused mail that halts and records no mailed head.
- The notice steps keep which seam's notice carries the autonomy, the driver seam's and the pre-push check's, and that the verify-budget notice names the worktree unstamped (D2).
  The check of the stamp's format, `<line>; autonomy: <level>` as an exact string, goes: it is `orchcli.WithRunAutonomy`'s own answer (D5).
  A step now asserts only that the stamped notice carries the run's autonomy level and the unstamped one does not.
- The guard step keeps its assertions.

The two removed top-level tests get their ledger lines in the `loomcli` section, naming the steps of the family flow that now hold them,
and the format check names `orchcli`'s own answer as its reason.
One hub copy and one orch start go; `scankit.RequireFixtureBuilderCap` counts the sites inside `copyHubTemplate` once, so the cap's count does not change here.

**ImpactSummary:** Two loomcli tier1 tests become one serial family flow over one hub copy; only those two tier1 files change, and the builder cap's count stays the same.
