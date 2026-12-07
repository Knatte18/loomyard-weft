The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/autonomy-answerer/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/orchengine.TestSeamInvariants_AllowlistOnly:
internal/orchengine/seam_enforcement_test.go:52: internal/orchengine: stale import allowlist entry "github.com/Knatte18/loomyard/internal/beamsetting" is imported by no production file; remove it
internal/orchengine/seam_enforcement_test.go:52: internal/orchengine: stale import allowlist entry "github.com/Knatte18/loomyard/internal/driftengine" is imported by no production file; remove it
internal/orchengine/seam_enforcement_test.go:52: internal/orchengine: stale import allowlist entry "github.com/Knatte18/loomyard/internal/loomengine" is imported by no production file; remove it
internal/orchengine/seam_enforcement_test.go:52: internal/orchengine: stale import allowlist entry "github.com/Knatte18/loomyard/internal/stopclass" is imported by no production file; remove it

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
