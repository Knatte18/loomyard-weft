```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that each set-premised fix covers every member of its set.

Left unchecked (no search of my own): F2, F5, F6, F7, F9, F10, F11. For F7, F9 and F11 I relied on the fixer's earlier grep and the files already in context. F4 is held for the parent, and F12–F16 are single coverage gaps with no wider set.

Findings:

1. **LOW**: F8's fix to `internal/websterengine/doc.go` and `sequence.go` missed a third site with the same claim.
   - `docs/overview.md:774` still says webster "runs those batches in card order, refusing a backward dependency…".
   - This is false under `webster.batch_profile: dag`, which F8's premise says nothing prevents. `internal/batcher/batcher.go:27` promises card order only for adjacent-grouping batchifiers.
   - A matching wording would be "runs those batches in the order the batchifier returns them".

2. **LOW**: the change description's Design decisions bullet next to F5's edit still reads "The task asked for the start-of-batch context, the re-read tokens and the test time per batch…" (`_lym/landing/summary.md`).
   - F5's premise is that the description names things it must not. The tooling-names rule in the fix step also lists "the task".
   - The review's `fix` said to keep the rest unchanged, so this sentence was never rewritten. It can state the requirement itself, for example "Three figures are to be measured on one bench run: …".

F1 and F3 searches turned up no missed member:
- The other exact-string ref matchers (`websterengine/sequence.go` `refsIntersect`, `weaverengine/render.go` `usedCardEntries`, `batcher/boundary.go` `namesAny`) are outside F1's premise, which is about the dag graph.
- No other contract or stencil tells a strand to run a `**Verify:**` line itself.

Noted only, outside my lens: F10 collapses the `reads` fields, but `report.Journal` is still written verbatim and could carry a `## Batch …` line the same way.

Tool calls (3):
- Grep for batch-order wording across `internal`, `docs/overview.md` and `contracts`: my context held only the two websterengine sites and a differently worded grep.
- Grep for `**Verify:**` and `card-verify` in contracts and related packages: my context held only the weaver stencil.
- Grep for `.Uses`/`.Targets` readers plus the body of `websterengine/sequence.go`: my context held only the first lines of that file.
