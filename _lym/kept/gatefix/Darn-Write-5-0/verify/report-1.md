The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-dotnet-clr-crash/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmwire.TestDecodePairing/FieldNames:
internal/farmwire/pairing_test.go:220: RunResult JSON field names = ["started" "exit_code" "guard_kills" "process_cap" "memory_cap" "timed_out" "stray_files" "low_free_space" "refusal" "unpack_seconds" "prebuild_seconds" "command_seconds" "build_reused,omitempty" "crash_reports,omitempty"]; want...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
