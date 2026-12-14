The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-rust-support/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmwire.TestDecodePairing/FieldNames:
internal/farmwire/pairing_test.go:221: RunRequest JSON field names = ["tier" "commands" "env" "busy_quit_seconds" "memory_quit_bytes" "sample_period_ns" "watching" "memory_guarding" "pipe_wait_delay_ns" "timeout_seconds" "grace_seconds" "prebuild" "prebuild_parallel" "revision" "modified" "info_...

github.com/Knatte18/loomyard/internal/langtable.TestShipped_RowsKeepTheGateFactsOfEachLanguage/rust:
internal/langtable/langtable_test.go:53: Shipped().Lookup("rust").Gate mismatch (-want +got):
langtable.Gate{
... // 4 identical fields
RedFirst:            s"none",
RedFirstSharedBuild: false,
- 	FarmLanguage:        "",
+ 	FarmLanguage:        "rust",
BuildCache:          s"none",
Extras:              s"none",
Narrowing:           nil,
}

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AnUndeclaredDependencyKind:
internal/langtable/langtable_test.go:506: Parse() error = <nil>; want one containing "its farm dependencies kind \"cargo-lock\""

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
