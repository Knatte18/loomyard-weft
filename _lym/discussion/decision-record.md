## Goal

```markdown
A config write in lyt blocked for about ten minutes on the records push lock, which the board's pusher held while it waited out a network failure.

Idea: the pusher holds the lock only around the push itself, or a config write commits without it and leaves the push to the pusher.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
