# Make Weaver the shipped default implementer

`arras.implementer` now ships as `weaver` instead of `webster`, so a task that sets no implementer of its own builds its plan with Weaver.
Since its tuning, Weaver has beaten Webster on time and cost in both benches,
`docs/research/weaver-tuning-bench.md` and `docs/research/weaver-bench-quality-review.md`.

## Changes

- `internal/loomengine/arras.yaml`: the key's value is `weaver`, and its comment names Weaver as the default.
- `internal/loomengine/config_test.go`: the template test asserts `weaver` and is renamed to match.
- `internal/battencli/wire_seams_test.go`: the step that wrote a config layer naming weaver replaced `implementer: webster` in the template.
  That replace no longer matches anything, so the step writes the shipped template as it is, which already names weaver.
- `internal/weaverengine/active.go`: two comments called Webster "the setting's default".
  They now say Webster is the answer when no setting is wired or it cannot be read.
- `docs/overview.md`: the Weave row's paragraph names `weaver` as the key's default.
- `docs/research/README.md` and the two bench reports' preambles record the outcome.

## Design decisions

- The Go fallback in `weaverengine` stays Webster.
  It applies only when a reader passes no setting or the setting fails to read,
  and the readers that pass none use the active implementer's begun batches, which the fallback does not change.
  Changing it would go beyond a config change.
- Runs in flight keep their implementer: once either implementer has begun a batch, the run keeps it whatever the key says.
  A task that sets `implementer` through its own run settings is unaffected too.

## Merge danger

**Door:** two-way
**Blast radius:** implementer
