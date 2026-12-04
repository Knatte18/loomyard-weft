The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-dotnet-on-path/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmwire.TestDecodePairing/FieldNames:
internal/farmwire/pairing_test.go:213: Provision JSON field names = ["toolchain" "sends_toolchain" "extra_toolchains" "sends_extra_toolchains" "packages"]; want ["toolchain" "sends_toolchain" "packages"]
internal/farmwire/pairing_test.go:213: RunRequest JSON field names = ["tier" "commands" "env" "busy_quit_seconds" "memory_quit_bytes" "sample_period_ns" "watching" "memory_guarding" "pipe_wait_delay_ns" "timeout_seconds" "grace_seconds" "prebuild" "prebuild_parallel" "revision" "modified" "info_...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
