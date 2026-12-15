The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-drop-bolt-git-grants/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/internal/cardverify.TestRunner/a_raw_line_runs_inside_the_tenter_Confine_returns,_and_a_Confine_error_fails_it_unrun:
internal/cardverify/runner_test.go:118: RunLine(confined, slot-held) = "exited 126"; want the slot variable and the Go flags set inside tenter

github.com/Knatte18/loomyard/internal/shuttleengine.TestRunner_StartsSessionsInTenter/InAHubReadsBoltsConfigWithThisMachinesPathsAndProbesTheGuardedPaths:
internal/shuttleengine/tenter_test.go:286: guarded paths = ["/home/u/.claude/plugins" "/opt/lym/bin" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenter1055336691/001/.lym/config" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenter1055336691/001/.lym/gate/prebuilt" ...
/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenterInAHubReadsBoltsConfigWithThis1875474720/002/tmux-a" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenterInAHubReadsBoltsConfigWithThis1875474720/002/tmux-b" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsI...
kd5h/tmp/lym-1001/rdvbw/lym/tenter-git"]; want ["/home/u/.claude/plugins" "/opt/lym/bin" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenter1055336691/001/.lym/config" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenter1055336691/001/.lym/gate/prebuilt" "/srv/lf/kd5...
m-1001/rdvbw/TestRunner_StartsSessionsInTenterInAHubReadsBoltsConfigWithThis1875474720/003/config" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenterInAHubReadsBoltsConfigWithThis1875474720/003/hooks" "/srv/lf/kd5h/tmp/lym-1001/rdvbw/TestRunner_StartsSessionsInTenterInAHubReadsBo...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
