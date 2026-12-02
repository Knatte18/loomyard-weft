---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: /home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/gate.yaml:5
    summary: "The Goal's hub step, farm: false on tier0 and tier1, and the operator decision that tier1 does not run on the farm, are built by no change; the hub's gate.yaml lives in the hub's own repository, so tier1 still goes to the farm after landing"
    fix: "Leave the code in place; the hub write is outside this diff's write surface and must wait until a lym binary with this change is installed, since the strict gate config load refuses an unknown tier key. For the hub orch or the operator to apply from the prime worktree once that binary is installed: lym config gate --set tiers.tier0.farm=false and lym config gate --set tiers.tier1.farm=false. The run's parent rules whether that step follows this task's landing or goes to a board note for a follow-up task."
---

### [MEDIUM] The hub's farm: false on tier0 and tier1 is left undone

**Location:** /home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/gate.yaml:5
**Issue:** The board entry's Idea says "This hub sets it on tier0 and tier1, so only tier2 and above go to the farm",
and its operator decision says "Tier1 does not run on the farm."
The diff adds the key and the routing rule but sets it on no tier.
The hub's gate config is `_bolt/_lym/config/gate.yaml`, tracked in the hub's `_bolt` repository, not in this worktree's repository, so this diff cannot carry the write.
The change description's `## Design decisions` names the write as a later `lym config gate --set` after install, but nothing records who makes it or when.
Until someone makes it, tier1 keeps running on the farm against the operator's decision.
The lens `code-scope` raised this; the handler's own review reached the same finding.

## Notes on the focus directives

- `farmRoute` reads `e.request.host`, the call's own `--host`, and not `placeOn`, the resolved `beam.gate_host`.
  `run.go:486` refuses any `--host` value not exactly in `beamsetting.GateHostValues()`, so a value in another case never reaches the route.
  Inherited, copies, overlay and temp-checkout runs stay local even under `--host farm`, because the new clause is ANDed after those guards.
  `detachfront.go:392` forwards `--host`, so a detached run keeps the call's override.
  No defect.
- The `farm` key decodes through the `tierFile` yaml tag on every load path: the strict load, the whole-tier `--set` and the dotted-path set.
  `green.go`'s tier fingerprint leaves `NoFarm` out, which is correct, because placement does not change a run's result.
- `template.yaml`, both `doc.go` files and the `GateHostFarm` and `dobbyengine/template.yaml` wording ("when its tier cannot go to a farm") agree with the code.
  The template's `More keys` drops the stale "Six" tally.
- The new `TestFarmRoute` rows and the `TestLoadConfig` every-key row check what their names say, and none duplicates another.
- Merge danger: the key defaults to true, so existing configs keep their meaning, and the diff writes nothing outward.
  `two-way` and `gate` hold for the diff itself.
  The deferred hub write is what would make an older binary refuse the hub's gate.yaml, and that write is not part of this diff.

## Rejected

- None.
