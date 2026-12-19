---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The subpath template writes no batcher config, since a rig hub wires without a seed; its Build seeds the shipped stencils, which validate with no run state reads, and the '.' template's Build does the same."
  - id: F3
    disposition: fixed-differently
    reason: "Card 22 plans no edit for a figure other than 0, as proposed. Cards 15 and 21 now also read their package's tier0 git_calls before they commit, since no card could otherwise fix a miss that only card 22 measures."
  - id: F4
    disposition: fixed-differently
    reason: "The setup runs inside the host-run t.Run, because ApproveTenter skips and would otherwise skip the whole flow (internal/testkit/lymbin/tenter_linux.go:82-83). It follows the fixture's order and adds the pushed batch commits, the batch report and the state and git config directories."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The undeclared tier is set as the list path gates.webster.tiers. The absent gate.yaml cannot be made by removing a file on a hub, where LoadConfig then names lym fabric reconcile (internal/gateslot/config.go:397-401), so the case points geom.GateConfig at the real gateslot.LoadConfig over an empty directory outside every hub. No fallback fixture is needed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "cliRig.run executes at the pair's anchor directory rather than its code worktree; the two are the same at the '.' anchor, and the subpath rig needs the anchor."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: ruling
    reason: "Parent ruled to accept the gap; no plan change."
---

## Changes

All under `_lym/plan`. `lym loom validate-plan` answers ok after the last edit.

- `00-overview.md`: the two cut runs also share the inventory's preamble and index entry (F9); card 15 joins the ratchet decision (F5).
- `10-cli-outcome-rules.md`: `ValidateScopeFacts` drops the batcher fact; both batcher checks stay in `scopedValidate` (F12).
- `15-engine-cut.md`: ratchet target and step (F5); wrong test examples removed (F8); tier0 git read before the commit (F3).
- `16-cli-rig.md`: `cliRigSubpathTemplate` and `newCLIRigAtSubpath`, stencil seeding (F2); `run` uses `clihelp.ExecuteIn` (F11).
- `18-cli-reset-flow.md`: host-run setup (F4); tented step's wiring order (F6).
- `19-cli-wiring-flow.md`: serial standalone and wrongly-entered-hub steps (F1); subpath pre-run step (F2).
- `20-cli-verify-flow.md`: both config-refusal cases settled, one rig copy per case (F7).
- `21-cli-cut.md`: study preamble and index (F9); wrong test example removed (F10); holder of the subpath proof named (F2); tier0 git read before the commit (F3).
- `22-builder-caps-and-figures.md`: the card states the tier0 figure and edits no test for it (F3).

No test was added or changed, so none was red-checked.

## Self-check

- fix-consistency, LOW, card 18's setup list omits the batch report: fixed.
- fix-claims, LOW, card 18's setup list states an order the fixture does not use and omits the report: fixed.
- fix-affected-set, LOW, card 18's setup list omits the batch commits, the report and the empty `CLAUDE_CONFIG_DIR`: fixed (merged with the two above).
- fix-proposal, MEDIUM, nothing measures tier0 git calls while a cut card can still fix them: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- F13: the parent's entry "Plan review's undriven focus entries are accepted" (2026-12-19) says to accept the gap, and the next plan round does not drive focus entries 1, 3, 4 and 8 in full. No change to the plan.
