## Goal

```markdown
## Seen

On 2026-12-13 a triage line listed three burler notes that belong in one bundle.
The triage agent did not make the bundle: it escalated to the orch, because `lym board merge` keeps one note's title,
which named only the first of the three defects, and its prompt gives it no title to set.
The create write in `triageAgentWrites` (`internal/dobbyengine/triageagent.go`) lists kind, recipe, profile, priority, body, labels and project.

## Idea

A bundle's create write also sets a `title` that covers every note in the group,
in the prompt and in whatever the board lets the triage agent's strand write.
A group of one note keeps its title.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
