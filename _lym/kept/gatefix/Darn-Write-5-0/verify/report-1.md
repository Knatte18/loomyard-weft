The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/cliwire.TestDeriveCallerSet_CliwireOnly:
internal/cliwire/callerset_enforcement_test.go:67: Cliwire Sole-Wiring Invariant violated: standalonestate.Derive is pinned to internal/cliwire alone in production code, but found call sites in: [internal/reedengine/panebin.go] -- a <module>cli must derive its state directory through cliwire.Mod...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
