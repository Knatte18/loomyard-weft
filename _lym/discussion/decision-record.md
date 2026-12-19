## Goal

```markdown
The run relay's answerer for question #10009 (reedcli-ctrlc-smoke-flaky, a "No test seam" request, 2026-12-19) wrote a verdict that `internal/relayengine/answerer.go` could not parse:

`yaml: unmarshal errors: line 16: cannot unmarshal !!seq into string`

The agent gave a list where the verdict schema takes a string, so the question went to the orch with no reason.
Either accept a list there (joined into one string) or name the field's type in the answerer's prompt so the agent writes a string.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
