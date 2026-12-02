```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked the changed text against its sibling decisions, criteria and cross-references.

**Findings**

1. **MEDIUM**: D4's settings-block move has no ordering rule to match the flat-name change in D1 and D2.
   - **Changed text:** D1 says `motif`'s in-module move table takes over the flat `discussion_*` names. D2 now moves each flat `loom.discussion_<leaf>` "to the same flat name in `motif`", which `motif`'s own table nests later. D2 also says "Every flat name keeps its flat name through the cross-module pass and is nested only by the new module's own table". D4 is unchanged: `configreg.MoveSettings` and `configreg.MoveRunSettings` "apply the cross-module table inside each settings block".
   - **Summary:** In files, D2 runs the cross-module pass first. D4 gives settings blocks no such order. Before the fix, flats moved straight to their nested path, so order did not matter. Now a block holding `{loom: {discussion_max_bounces: 3}}` must have the cross-module move run before `motif`'s in-module move, or it stays as the flat `motif.discussion_max_bounces`. The read paths would then pass that flat key to `PrepareRunSettings`. That function refuses a top-level old name its module's move table holds, so the run seed or profiles check fails. This breaks D5's Bound that a read never refuses on an old name.
   - **Evidence:** `internal/configreg/runsettings.go:175-201`: `MoveSettings` loops `Modules()` in name order, calling each module's `MovedKeys` in turn. Its doc at `internal/configreg/runsettings.go:40` says "A top-level old name of the module's Spec.MovedKeys is refused naming both full names".
   - **Twin left unchanged:** D4 needs the same sentence D2 has: the cross-module table runs first in a block, before any module's own moved keys.

2. **LOW**: the Constraints bullet on the new modules' hub base files overreaches.
   - **Changed text:** "A clone and `lym fabric reconcile` seed nothing, so the file the pass creates is the only one they write."
   - **Summary:** Those calls also write other modules' hub files. An absent hub-wide module's file starts as the header-only base whatever `SeedDefaults` says, so "the only one they write" is false. The sentence means only the `jacquard` or `motif` file.
   - **Evidence:** the `internal/configsync/configsync.go` doc of `ReconcileHubWideAt`: "Otherwise an absent file starts as the header-only base." The `SeedDefaults` skip at `configsync.go:515-530` applies only to `!m.HubWide`.

The other cross-references agree with each other and with the review's fixes:

- D1 against D2 on the bare `discussion` entry and the flat names.
- D3, D5, D7 and the Auto-mode bullet all name `lym config reconcile --layer default --apply` for the stub.
- D5's Bound against D2's list of reconcile sites.
- Constraints bullet 1 against D4.
- AC1's fixture against D3's `loom` rules.
- The configreg acceptance criterion against D4 and D5.

I created no throwaway repository.

Tool call: I read `internal/configreg/runsettings.go:160-222` to see the order in which `MoveSettings` and `MoveRunSettings` apply move tables in a settings block. My context had only the `PrepareRunSettings` and `checkProfiles` spans.
