The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-refuses-during-deploy-gap/.lym/verify/verify-1.log

Log tail:

time=2026-12-19T22:20:44.909+01:00 level=WARN msg="gate test: the run passed the process cap; killing its processes" trace=85f4e5fbe6536ae6 processes=1101 cap=1024
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound/AStrayFile (0.57s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound/TheProcessCap (0.64s)
time=2026-12-19T22:20:45.783+01:00 level=WARN msg="gate: the memory guard killed a test binary and every process it started" trace=c3a019513d0d20d2 binary=/tmp/lym-1000/rtggv/TestTheCommandsModeRunsTheGatesOwnAttemptTheResultCarriesWhatTh3050314095/001/ab12/tmp/lym-1000/rp8pk/hog.test pid=2997674 dir=/tmp/lym-1000/rtggv/TestTheCommandsModeRunsTheGatesOwnAttemptTheResultCarriesWhatTh3050314095/001/ab12/tree filter="" held_mb=1 reason="it held 1 MB, over gate.memory_quit_mb's 0 MB, a limit the processes a test binary starts count toward: the binary held 1 MB itself and started no process" slice_pressure=false
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound/AMemoryGuardKill (1.64s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/AResultTooLargeForAFrameEndsTheRunWithNoResult (3.01s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound/ACPUWatchdogQuit (3.14s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound (0.00s)
time=2026-12-19T22:20:51.890+01:00 level=INFO msg="gate test: go build of lym ended" trace=b23450866083a443 error=<nil>
time=2026-12-19T22:20:51.893+01:00 level=INFO msg="gate test: spawning tier command" trace=b23450866083a443 tier=tier1
time=2026-12-19T22:20:51.940+01:00 level=INFO msg="gate test: tier command ended" trace=b23450866083a443 tier=tier1 exit=0 error=<nil>
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/APrebuildBuildsLymWithTheRunsOwnSettings (7.37s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt (0.00s)
PASS
lym test cost: {"processes":38,"git_calls":30,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":304452027,"write_bytes":141892417,"read_calls":65254,"write_calls":10979,"minor_faults":315410,"major_faults":3,"voluntary_switches":20855,"involuntary_switches":31569},"user_seconds":20.207879000000002,"system_seconds":1.797573}
ok  	github.com/Knatte18/loomyard/internal/farmlive	7.434s
gate test: tier5 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier5 computed host farm:septim wait 3.1s discovered 37 passed 36 failed 0 skipped 1 wall 56.2s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T212052Z-tier5-2861367.log
gate test: started 1 test binaries in tier5
{"error":"gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 78a670ff7418 and this hub's is build 8595ce832a1f, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
gate test: farm skips: the farm skipped 8 tests for a missing program or host capability, and 1 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
