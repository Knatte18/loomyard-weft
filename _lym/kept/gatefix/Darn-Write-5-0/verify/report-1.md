The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/area-claude-first-boot/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine.TestCompletionSignal_NegativeVerdictReturnSites:
internal/shuttleengine/completionsignal_enforcement_test.go:208: Completion Signal Invariant tripwire: the negative-verdict return site set in [wait.go attach.go stop.go apierrorretry.go accountrelaunch.go] has drifted from its audited state.
checkLivenessTick [OutcomeDied]: found 4, audited 3
a NEW negative-verdict return must consult allOutputFilesExist over the run's OutputFiles before it finalizes — directly, or via classifyDeadlineExpiry / finishedDespiteMechanismFailure / soleFinishedCandidate. Confirm the new site does, then add it to auditedNegativeVerdictReturns with its ow...
See the Completion Signal Invariant in wait.go's file doc comment and in PATTERN-shuttle-provider-seam.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
