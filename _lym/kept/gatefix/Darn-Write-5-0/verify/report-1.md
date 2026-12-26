The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/goal-interview/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit/envkit.TestSeamMarkers_ReflectiveTestsAreMarked/RealTree_EveryReflectiveTestIsMarked:
internal/testkit/envkit/envkit_test.go:536: internal/battencli/wire_seams_test.go: TestWire_EverySeamFilled reaches envkit.NilSeams but its //lym:seam markers miss internal/loomshed#GoalApprovalDeps, internal/shedrecipe#GoalApprovalEnv; way forward: add a `//lym:seam <unit>#<Type>` line for each...
internal/testkit/envkit/envkit_test.go:536: internal/loomcli/wiring_darn_test.go: TestWire_RecipeSeams reaches envkit.NilSeams but its //lym:seam markers miss internal/loomshed#GoalApprovalDeps, internal/shedrecipe#GoalApprovalEnv; way forward: add a `//lym:seam <unit>#<Type>` line for each stru...
internal/testkit/envkit/envkit_test.go:536: internal/testkit/envkit/envkit_test.go: TestFullEnv_FillsEverySeam reaches envkit.NilSeams but its //lym:seam markers miss internal/loomshed#GoalApprovalDeps, internal/shedrecipe#GoalApprovalEnv; way forward: add a `//lym:seam <unit>#<Type>` line for e...
internal/testkit/envkit/envkit_test.go:536: internal/testkit/envkit/envkit_test.go: TestNilSeams_ReportsExactPaths reaches envkit.NilSeams but its //lym:seam markers miss internal/loomshed#GoalApprovalDeps, internal/shedrecipe#GoalApprovalEnv; way forward: add a `//lym:seam <unit>#<Type>` line f...
internal/testkit/envkit/envkit_test.go:536: internal/testkit/envkit/envkit_test.go: TestNilSeams_SkipsNilLegalPaths reaches envkit.NilSeams but its //lym:seam markers miss internal/loomshed#GoalApprovalDeps, internal/shedrecipe#GoalApprovalEnv; way forward: add a `//lym:seam <unit>#<Type>` line ...

github.com/Knatte18/loomyard/internal/battencli.TestDobbyRunCells_ReadsTheRunsFromDisk:
internal/battencli/overview_test.go:457: first read mismatch (-want +got):
map[string]battencli.RunCells{
"future-key": {State: "running", Stage: "Plan", InStage: "-"},
"run-a": {
State:      "running",
- 		Stage:      "6.12 Plan-Write",
+ 		Stage:      "6.13 Plan-Write",
InStage:    "2h00m",

github.com/Knatte18/loomyard/internal/battencli.TestDobbyRunCells_ResolvesTheChildPairAgainInEachRunShedSpell:
internal/battencli/overview_test.go:603: read in the first Run-Shed spell mismatch (-want +got):
map[string]battencli.RunCells{
"run-a": {
State:      "running",
- 		Stage:      "6.12 Plan-Write",
+ 		Stage:      "6.13 Plan-Write",
InStage:    "2h00m",
Unreadable: false,

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_child_at_the_implementer_row_shows_its_implementer_beside_the_row:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{
State:      "running",
- 	Stage:      "6.17 Weave · Weaver",
+ 	Stage:      "6.18 Weave · Weaver",
InStage:    "30m",
Unreadable: false,
... // 2 identical fields

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_child_row_that_does_not_run_shows_begun_batches_and_open_agents_stopped,_and_a_failed_batch_left:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{
State:      "running",
- 	Stage:      "6.17 Weave · Weaver",
+ 	Stage:      "6.18 Weave · Weaver",
InStage:    "30m",
Unreadable: false,
... // 2 identical fields

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_child_at_the_implementer_row_lists_its_batches_with_their_state,_time,_card_count,_tokens_and_agents_after_the_count_left:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{
State:      "running",
- 	Stage:      "6.17 Weave · Weaver",
+ 	Stage:      "6.18 Weave · Weaver",
InStage:    "1h00m",
Unreadable: false,
... // 2 identical fields

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_child_row_in_a_review_segment_takes_its_segment's_number:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{
State:      "running",
- 	Stage:      "6.13 Plan-Burler-Review",
+ 	Stage:      "6.14 Plan-Burler-Review",
InStage:    "30m",
Unreadable: false,
... // 2 identical fields

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_child_with_no_history_takes_batten's_last_entry_as_its_stage_start:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{
State:      "running",
- 	Stage:      "6.12 Plan-Write",
+ 	Stage:      "6.13 Plan-Write",
InStage:    "40m",
Unreadable: false,
... // 2 identical fields

github.com/Knatte18/loomyard/internal/battencli.TestOverviewRunCells/a_run_in_Run-Shed_shows_the_child's_producer,_numbered_under_Run-Shed's_number,_and_its_time:
internal/battencli/overview_test.go:274: overviewRunCells() mismatch (-want +got):
battencli.RunCells{

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
