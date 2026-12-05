## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

In the `gocache-trim-auto` landing, eleven `TestArea` subtests in `internal/areacli` (tier2) failed the landing gate and passed on a second run of the same head, so no fixer ran.

## Idea

Find what makes them fail under the landing gate's load, such as a timeout, a shared resource or a race, and make them hold on the first run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
