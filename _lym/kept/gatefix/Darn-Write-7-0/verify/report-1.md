The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tmuxkit-closure-cut/.lym/verify/verify-5.log

Failures:

github.com/Knatte18/loomyard/internal/shedverbs.TestLoopIntegration_ChildTreeDiesWithLoop/a_lym_end_stops_the_run_as_deliberate,_naming_the_ending_process:
internal/shedverbs/loop_unix_integration_test.go:53: timed out after 30s waiting for the keeper to mark the loop's exit status
internal/shedverbs/loop_unix_integration_test.go:84: stderr:
loop log:
lym shed: loop 5cad9966d72cd0ca starting
{"envelope_path":"/srv/lf/grq1/tmp/lym-1001/rr7gk/TestLoopIntegration_ChildTreeDiesWithLoopa_lym_end_stops_the_ru2421099994/001/steps/1e885a485d49b41e.json","error":"shedverbs: step A interrupted (exited: signal: terminated; command: /srv/lf/grq1/tmp/lym-1001/rux9z/go-build3356706543/b1457/shedv...
","steps":1,"stop":"interrupted","trace_copy":""},"ok":false,"run_id":"run-1","trace_file":"","transient":""}
lym shed: loop 5cad9966d72cd0ca process 129807 exited: exit status 1
status file (read error <nil>):
{
"current_producer": "A",
"state": "failed",
"error": "shedverbs: step A interrupted (exited: signal: terminated; command: /srv/lf/grq1/tmp/lym-1001/rux9z/go-build3356706543/b1457/shedverbs.test step); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step r...
"pause_requested": false,
"activity": {
"now": "A",
"last": "",
"wait": "shedverbs: step A interrupted (exited: signal: terminated; command: /srv/lf/grq1/tmp/lym-1001/rux9z/go-build3356706543/b1457/shedverbs.test step); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step ru...
},
"history": []
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
