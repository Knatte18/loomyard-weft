## Goal

```markdown
## Seen (2026-11-29, Neve, lym deployed from main 25108256e)

`lym config beam --set autonomy=unattended` is refused: "config would not load after this write: unmarshal beam config: yaml: cannot decode !!str `unattended` as a !!bool".
`internal/beamsetting` and `internal/dobbyengine/config.go` take `unattended`, so some loader of the beam config the write check runs still types `autonomy` as a bool.
So the unattended level cannot be set in any hub.

## Idea

Find the beam config struct that decodes `autonomy` as bool and give it the level type `dobbyengine` uses; add a test that `lym config beam --set autonomy=unattended` lands and reads back.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
