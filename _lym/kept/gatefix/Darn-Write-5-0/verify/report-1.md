The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tender-sandbox-hub-reach/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/tendercli.TestPauseAndResume_ApplyTheCallerRules:
internal/tendercli/cli_test.go:521: sandbox run [resume]: ok=false error="pause: the call is outside the caller's own reach, and whether the caller's hub owns this hub as a sandbox cannot be settled: find the hub own: creel: no hub with the shortname \"own\" is recorded on this machine; way forw...
internal/tendercli/cli_test.go:521: sandbox run [pause pair]: ok=false error="pause: the call is outside the caller's own reach, and whether the caller's hub owns this hub as a sandbox cannot be settled: find the hub own: creel: no hub with the shortname \"own\" is recorded on this machine; way ...
internal/tendercli/cli_test.go:521: sandbox run [resume pair]: ok=false error="pause: the call is outside the caller's own reach, and whether the caller's hub owns this hub as a sandbox cannot be settled: find the hub own: creel: no hub with the shortname \"own\" is recorded on this machine; way...
internal/tendercli/cli_test.go:521: sandbox run [revive pair]: ok=false error="pause: the call is outside the caller's own reach, and whether the caller's hub owns this hub as a sandbox cannot be settled: find the hub own: creel: no hub with the shortname \"own\" is recorded on this machine; way...
internal/tendercli/cli_test.go:525: live entries after the sandbox run's resumes = [{Scope:hub PausedAt:2026-12-16 19:23:35.190255375 +0100 CET GraceEnd:2026-12-16 19:23:45.190255375 +0100 CET Caller:lym:orch Sessions:[] ResumedAt:0001-01-01 00:00:00 +0000 UTC Machine: HoldReason:}]; want none

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
