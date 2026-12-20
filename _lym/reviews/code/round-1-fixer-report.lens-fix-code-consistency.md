```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1/F2 change set in `internal/tendercli/cli_test.go` for consistency with its surroundings.

Findings whose set I left unchecked: none. Both were checked from context:
- **F1:** every `childTests` row now gets its own decoy. In the board rows and the pair-probe step, a silently failed install still leaves a gate that fails the assertion.
- **F2:** the new header sentence is true of all three flows.

no findings

No further tool calls.
