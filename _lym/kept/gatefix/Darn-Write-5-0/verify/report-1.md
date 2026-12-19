The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/land-notice-missing-on-landing/.lym/verify/verify-4.log

Log tail:

--- PASS: TestDescribeStep/a_spawn_that_fails_records_no_agent,_drops_the_landings_and_tells_the_orch_why/NearestOrchUnreadable (0.13s)
--- PASS: TestDescribeStep/a_spawn_that_fails_records_no_agent,_drops_the_landings_and_tells_the_orch_why (0.00s)
--- PASS: TestCountLandingsAndTidy/a_wait_at_a_usage_limit_moves_the_deadline_out_by_the_time_waited,_and_an_unreadable_wait_leaves_it/Waited (0.20s)
--- PASS: TestCountLandingsAndTidy/a_wait_at_a_usage_limit_moves_the_deadline_out_by_the_time_waited,_and_an_unreadable_wait_leaves_it (0.00s)
--- PASS: TestCountLandingsAndTidy (0.08s)
--- PASS: TestDescribeStep/a_record_that_fails_posts_why,_and_the_next_landing_rewrites_again/Refused (0.13s)
--- PASS: TestDescribeStep/a_record_that_fails_posts_why,_and_the_next_landing_rewrites_again (0.00s)
--- PASS: TestDescribeStep (0.10s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":3,"kernel":{"read_bytes":22035729,"write_bytes":101049386,"read_calls":93635,"write_calls":52256,"minor_faults":0,"major_faults":0,"voluntary_switches":1,"involuntary_switches":0},"user_seconds":3.5980849999999998,"system_seconds":1.3944}
ok  	github.com/Knatte18/loomyard/internal/dobbyengine	6.559s
--- PASS: TestClaudeTermsOnlyInClaudePlaces_SpecsAndGoLiterals (7.62s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":28127307,"write_bytes":2520942,"read_calls":6380,"write_calls":1699,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":2.480866,"system_seconds":0.156275}
ok  	github.com/Knatte18/loomyard/contracts/stencils	7.936s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.8s discovered 1587 passed 1587 failed 0 skipped 0 wall 25.4s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T204757Z-tier1-2450492.log
gate test: started 2 test binaries in tier1
gate test: the scope is empty, so tier5 runs no command
gate test: tier5 computed host local wait 0.0s discovered 0 passed 0 failed 0 skipped 0 wall 0.0s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T204758Z-tier5-2450492.log
gate test: started 0 test binaries in tier5
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 vet host farm:septim wait 81.6s discovered 0 passed 0 failed 0 skipped 0 wall 104.8s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T205104Z-tier0-2450492.log
gate test: started 0 test binaries in vet tier0
gate test: tier0 waits for a listed peer that can take it: the farm listener is draining: the lym binary was replaced: the farm listener is to be replaced by a new one
{"error":"gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 640e73fa36fb and this hub's is build f0f8dc96c44b, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
