The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/sampler-start-at-once/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/contracts/stencils.TestStencils_NoUnboundedAskOperator:
contracts/stencils/parentdirective_test.go:191: stencil "sampler-template-agent": "Ask the operator first only when the brief leaves open which step comes first or how a step is done" tells the agent to ask the operator; a spawned role escalates to its parent

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
