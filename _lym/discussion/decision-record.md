## Goal

```markdown
## What

Make Weaver the shipped default implementer of the Weave row.
In `internal/loomengine/arras.yaml`, set `implementer: weaver` and rewrite the key's comment so it names Weaver as the default.
Fix any test or doc that states Webster is the default.

## Why

The tuned Weaver beat Webster on time and cost in both benches since its tuning:
`docs/research/weaver-tuning-bench.md` and `docs/research/weaver-bench-quality-review.md`.
Add the outcome of this change to their entries in `docs/research/README.md`.

## Scope

A config flip only. A run keeps the implementer that began its first batch, so runs in flight are unaffected.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
