The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/weave-batch-skew-misclassed/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/contracts/stencils.TestJobTexts_JobPhraseOnlyInItsOwner:
contracts/stencils/jobtexts_test.go:409: gatefix-body-card: "Commit it as its own commit with the subject `fix: <summary>`, where `<summary>` says what the fix repairs" states a gate fixer's commits, which gatefix-fragment-commit-rules owns; include or name the owner instead

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
