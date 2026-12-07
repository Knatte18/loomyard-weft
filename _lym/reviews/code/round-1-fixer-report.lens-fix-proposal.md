```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (`**Blast radius:** autonomy`).

**LOW**: `_lym/landing/summary.md`, `## Merge danger`, `**Blast radius:** autonomy`. The proposed word does not cover the triage wording the finding says it covers; `board` does.

- **Concrete case:** a hub that is not at full autonomy, with its bundled-fixes project named only in its board rules and no `board.bundled_fixes_project`. Triage still runs there and now loses that placement, though the autonomy module's release plays no part.
- **Evidence:** `contracts/orchrole/role-triage.md` says triage is driven by `beam.triage_cadence` and sent by the dobby, and "Without an instruction from the autonomy module's mail you propose the bundles to the operator." So the changed placement rule at line 45 applies outside autonomy.
- **Better word:** both effects, the draft release and the project a bundled fix is put in, act on board tasks, and both are keyed on a new `board.yaml` key. `contracts/specs/loom-final-summary-spec.md:42` allows "a module, a role or `board`".

Throwaway repositories created: none.

Tool calls:
1. Grep for "blast radius": my context lacked the spec's definition of the line.
2. Read the head of `role-triage.md` and grep for the triage agent in Go: my context lacked when triage runs and whether it depends on autonomy.
