```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 fix covers every member of the sets the finding names (readers of `OpenBlockingDecisions`, statements of the class-decision exception, tests and fixtures resting on it).

Findings left unchecked: none.

no findings

- `OpenBlockingDecisions`: no reference remains in the searched `.go`, `.md`, `.yaml` or `_lym/landing` files.
- Class-decision exception: no remaining help text, doc comment or change-description sentence states that an unattended accept leaves such entries out. `internal/shedadapters/bouncer.go:166` ("which the arbiter may rule on") and `:179` describe how the Bouncer routes a round and what a recorded accept does there, not what the verb permits.
- Tests: `internal/loomcli/circling_integration_test.go:163` covers an unread input and does not depend on the removed filter. My search turned up no other test asserting that an unattended accept passes decision-class BLOCKING entries.

Tool calls:
1. Repository-wide grep for the exception's wording and field name (`docs/research`, plan and review directories excluded): to rerun F1's search more broadly than the parent's patterns.
2. Grep of test files for unattended accept and `EscalationFacts`, plus `circling_integration_test.go`: my context lacked the tagged-tier tests, which the gate run did not cover.
