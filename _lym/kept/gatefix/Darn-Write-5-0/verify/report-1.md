The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/full-knock-off/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_GateAndVerifyStalls/UnderFullTheGateStallIsPostedOneIntervalAfterItsChase:
internal/dobbyengine/runstall_test.go:435: Slack posts = ["[operator] knock-off task gate-100|1792929600000000000: a gate slot held at Plan-Write past its bound for 64 minutes; nothing settled it since its chase fell due at 2026-10-25T12:53:00Z; way forward: reply here with how to settle it"]; w...

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/OnePostUnderHaltsWhateverTheTicks:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/ACancelUnderWayKeepsThePostedKey:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/ARunThatLeftTheListingLosesItsMemory:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/AFailedLevelReadKeepsThePostedKey:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/APauseAndResumeOfTheRunPostsNoSecondTime:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/AFailedPostIsTriedOnTheNextProbeTick:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/ASecondHaltOfTheRowGetsAKeyAndAPostOfItsOwn:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",
" 3 at this row; lym settled what its bounds allow and handed the",
" halt back; way forward: reply here with how to settle it",

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_OperatorVerdictIsPosted/OnePostUnderFull:
internal/dobbyengine/knockoff_test.go:280: Slack posts mismatch (-want +got):
[]string{
strings.Join({
"[operator] knock-off",
+ 		" ",
"task Code-Review/k1: blocked at Code-Review, class unnamed, halt",

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
