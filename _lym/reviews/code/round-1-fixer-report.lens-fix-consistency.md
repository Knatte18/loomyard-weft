```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

1. **LOW**, `internal/batcher/dag_test.go`, the new rows in `TestDAGBatchifier_KeepsDependenciesInOrder`: the function's doc comment no longer describes them all.
   - The comment says that in each blocked row the dependant fits the first batch "at 73 or 74 within 80", and that the awaited card "peaks at 132 alone".
   - In the created-file row, `internal/a/new.go` has no size, so by the `11 + messages + lines` arithmetic the file's other comments use, the dependant peaks at about 53 and the awaited card at about 112.
   - In the delete row, the dependant (`c2.go#Old`, no size) peaks at about 53.

2. **LOW**, `contracts/specs/implementer-spec.md:33-35`, twin of the F2 change: it still says weaver forms its `dag` batches "from the cards that remain".
   - A begun, unrecorded batch is among the remaining cards but is no longer re-formed.
   - `internal/weaverengine/doc.go` and the change description now say this ("only the cards outside it are grouped again").

3. **LOW**, `docs/overview.md:774`, twin of the F8 change: it says webster "runs those batches in card order".
   - F8 replaced the plan-card-order claim in `internal/websterengine/doc.go` and `sequence.go` with the dependency promise, and left this one.
   - The sentence names `webster.batch_profile`, which can be set to `dag`, where batches are not contiguous runs of cards.

Outside this lens: `internal/batcher/doc.go` still says "A recorded partition is therefore never regrouped". Weaver already regrouped on each begin before this fix.

Tool calls:
- grep over `internal`, `contracts` and `docs/overview.md` for stale phrases and Verify, dag and partition mentions: these twin sites were not in context.
- `sed` and grep of `implementer-spec.md`, `docs/overview.md` and `internal/runplan/doc.go`: their text was not in context.
