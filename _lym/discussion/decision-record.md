## Goal

```markdown
lym formats the source files a task branch changed before each verify gate and once a build row is done (`internal/sourceformat`).
Not every user wants that, so a hub can turn it off (operator, 2026-12-13).

## Design

- A boolean `gate.format`, on by default, read through the layered config like every other `gate` key.
- Off, the format step neither runs before a verify gate nor after a build row, and writes no formatting commit;
  everything else about the gates stays as it is.
- `lym loom fmt`, which formats named Go files on demand, works whatever the key says.
- `lym config gate` lists and documents the key, and `docs/languages.md` and the gate docs name it where they describe the step.

A per-language skip list is out of scope.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): Remove the lym loom fmt verb

Decision: Remove the lym loom fmt verb and its code, tests and docs. gate.format is the one control over formatting; a user who wants to format files by hand runs the language's own tool, such as gofmt or ruff format. Code the format step itself uses, such as the in-process go-format kind in internal/sourceformat, stays.

Rationale: Operator, 2026-12-13: the verb is a leftover. Agents were once told to run it before a gate; since 1ab8c53b5 lym formats by itself and no stencil names it, it formats Go alone, and it sits under loom, which is not where formatting belongs.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
