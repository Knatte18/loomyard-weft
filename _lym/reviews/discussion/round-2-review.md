---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: D2 now has the pass create an absent target file at the old file's layer on every site, clone and lym fabric reconcile included. D3 stubs the hub tapestry.yaml only once its values are in jacquard.yaml. The Constraints bullet places the seed inside each module's own turn, after the pass. A tier0 configsync row with SeedDefaults off covers it.
  - id: F2
    status: resolved
    answer: D2 expands an area entry to its leaves before MoveKeys and drops an old leaf only where the same new leaf is set. AC1's fixture holds a hub motif.yaml with a different reviewer_fan and asserts both outcomes.
  - id: F3
    status: resolved
    answer: D4 names the movers (checkProfiles and the battencli seed) and the refusers (PrepareRunSettings itself, hence validateRunSettings, and the profiles set). The configreg criterion asserts the refusal and the tolerance on different entry points.
  - id: F4
    status: resolved
    answer: Fixed differently and accepted. The cross-module table moves a scalar loom.discussion straight to motif.discussion.model and keeps each flat name flat for motif's own table to nest, which avoids the non-mapping collision the proposed fix had. AC1 asserts motif.discussion.model is opus.
  - id: F5
    status: resolved
    answer: D3 adds every file the pass creates, rewrites or removes, tapestry.local.yaml included, to snapshotConfig and restoreConfig, and names snapshotBoardConfig for the default-layer apply.
  - id: F6
    status: resolved
    answer: D3 names lym config reconcile --layer default --apply from the prime as the one remover of the stub and makes reconcileDefaultLayer remove it. D5 names the right command per layer.
  - id: F7
    status: resolved
    answer: Settled by the added entry titled "Added after Discussion (parent, 2026-12-02) - Land config-version-skew first", which picks option (a). The Open risks bullet and question ledger Q6 still call the ordering open, and the fixer may drop them, but this incremental round raises no new non-BLOCKING finding.
  - id: F8
    status: resolved
    answer: D2 has the pass report each file it creates, rewrites or removes, and each moved line, in the reconcile's results, so the walk's hub and worktree commits and the moved-keys notice carry them.
  - id: F9
    status: resolved
    answer: D3 makes an emptied hub loom.yaml the header-only base and removes an emptied worktree loom.yaml over a hub base, or an emptied loom.local.yaml. AC1's fixture holds a hub loom.yaml with only a discussion block.
  - id: F10
    status: resolved
    answer: D7 adds the Layers rule and the Local files section, and the Review criterion names both.
  - id: F11
    status: resolved
    answer: Fixed differently and accepted. The criterion names tier0 rows of loomengine's TestLoadConfig_Loads and TestLoadConfig_Refuses, and the loom recipe tests are named at tier0.
  - id: F12
    status: resolved
    answer: The Constraints bullet now separates the file move in configsync and the walk from configreg's in-memory move on reads.
  - id: F13
    status: resolved
    answer: D5's Bound now covers every call of ReconcileAll and ReconcileHubWideAt, the single-pair reconcile included.
---

Every round-1 finding is resolved, and F7 is settled by the parent's added entry.
The four lenses ran.
No lens and no handler check produced a BLOCKING defect, and this is an incremental round, so no new finding is raised and the verdict is APPROVED.
The lens findings below are rejected for this round only because the incremental rule admits a new finding only at BLOCKING.
They are not rejected on their merits, and the plan writer and implementer can usefully read them.

## Rejected

- walkthrough F1 (MEDIUM, D2): on a dry run the module turns read the unmoved files from disk, so `lym config reconcile` without `--apply` reports a moved `discussion:` block as pruned. This is a misleading preview, not data loss, and below BLOCKING in an incremental round. The fix is for D2 to have the module turns of a call reconcile the pass's output bytes.
- walkthrough F2 (LOW, D2): "leaf" is undefined for a list value such as `discussion.advisors` or a tapestry OpenMaps path. A list should be one leaf, moved or dropped whole. Below BLOCKING.
- walkthrough F3 and existing-paths F-C (LOW, D3): in a checkout with no board dir, `reconcileBaseWorktreeFile` refills the header-only `loom.yaml` in the same call. An emptied standalone `tapestry.yaml` is removed, although there it is the strict base. Both affect only standalone checkouts, below BLOCKING.
- bound-breaker 2 and existing-paths F-B (LOW, D4/D5): the editor save of `lym config profiles` checks through `checkProfiles`, which tolerates old names, so D5's "every place a person writes a key refuses" misses that path. No value is lost. Below BLOCKING.
- interactions F-b (LOW, D4): it is unstated whether the profiles-set refusal judges the written value or the whole file. Below BLOCKING.
- bound-breaker 1 (LOW, D5): an older build's write into the `tapestry.yaml` stub is never read or warned of. The parent's T7-first ordering narrows the window. Below BLOCKING.
- bound-breaker 3 (LOW, D3): removing the stub while an older build still runs is undone by that build's reseed, and an older build's load in between fails on an absent base. The operator triggers it and the T7 ordering bounds it. Below BLOCKING.
- existing-paths F-A (LOW, D3): Seed-Child's `RemoveLocalOverrides` iterates only registered modules, so a stale `tapestry.local.yaml` an older build wrote survives and is later merged into `jacquard.local.yaml`. It needs an older build seeding after the walk, which the T7 ordering narrows. Below BLOCKING.
- interactions F-a (LOW, Open risks): the ordering bullet is settled by the added entry; noted under prior F7.
- interactions F-c (NIT, D2): "a second reconcile changes nothing" sits beside the operator's stub removal. Wording only.
