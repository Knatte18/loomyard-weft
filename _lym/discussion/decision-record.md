## Goal

```markdown
## Seen (2026-11-29, Neve)

Two darn writers in one hour, `webster-test-fixes` and `readopt-test-needs-replayer`, asked the orch by creel to run the one test their task's reported failure names.
`internal/darnengine/spec.go` says so by design: with `GateFixed`, "the writer asks its parent for the single run of the test a task's reported failure names".
The orch role forbids the orch any test run (`lym gate test` included), so each ask costs a round trip, and the writer then runs the call itself.

## Idea

Let the writer run that single reported-failure run itself, as it runs its single measuring run, and drop the ask to the parent from the darn stencil and `DarnTable`.
```

## Scope

## Decisions

### Added after Discussion (arbiter, 2026-11-30): No test seam

Decision: The darn writer's reported-failure run, and its tier3 exception, have no test: TestDarnSpec and TestWire_DarnRecipe only tell the gated Step 4 list from the ungated one, by the prefix of its no-gate item.

Rationale: The fix changes only a stencil's static prose, which PATTERN-test-speed says no test pins; the task is labelled bug and no other test can reach a stencil wording change.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
