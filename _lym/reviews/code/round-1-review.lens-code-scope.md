```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the decision that asks for it.

**Per change → decision**
1. The `--tier0-base` flag in gatecli builds goal point G1 and the parent entry A1. It covers the flag, the request field, the detach words, the refusals in `flagShapeRefusal` and `gateKeyRefusal`, `tier0BaseScope` and the `computeScope` branch.
2. `gateslot.Tier0BaseFlag` and `Tier0BaseCall` build G1 and A1: Finalize reaches the flag through them.
3. The landingshed wiring builds G1 and A1. It covers `Finalize.mergeInBase` set from `before.taskBase` in `mergeParent`, the `gateAndFix` switch, and the `verifyGate.tier0Base` field with its `gateCall` case. A1 names "the diff from the task's pre-merge fork point", so the merge base read before the merge is what was asked for.
4. The `passedByAnotherCall` prefix test (`!strings.HasPrefix(command, own+" ")`) is forced by change 3. Without it, a pass of the tier0-narrowed call would count as another verify's pass and could open `--diff`.
5. The doc and rule-file updates are forced by changes 1 to 3: gatecli `doc.go`, landingshed `doc.go`, the `arm.go` comment, the `template.yaml` comment, the cli `Long` text naming `--tier0-base`, `pattern/PATTERN-gate-slot.md` and `pattern/PATTERN-test-speed.md`.
6. The tests are forced by changes 1 and 3: the `cli_test.go` refusal rows, the `detachfront_test.go` words row, the new `scopes_integration_test.go` subtest and refusal, and the `verifygate_integration_test.go` rows.
7. The removed help line "Each tier's stderr summary line shows its slot wait as wait and its run time without that wait as wall." traces to no decision (finding 1 below).

**Per decision → changes**
- **G1** (Finalize's tier0 runs over the merged change when the parent moved): changes 1, 2, 3, 4, 5 and 6.
- **G2** (keep the whole set for the upkeep gate): no code change, which is what it asks. Upkeep is untouched.
- **G3** (the operator decides at promotion): this needs no code.
- **A1** (`--tier0-base` flag, tier1 and tier2 whole, upkeep unchanged): changes 1, 2 and 3. It also requires the change description to state that tier0 still runs whole at every adopt gate and at a Finalize with an unmoved parent and no other pass, and that no scheduled whole tier0 run on main exists. `_lym/landing/summary.md` ("Design decisions", last bullet) states all of that.

No decision lacks a change.

**Findings**
1. **LOW, class `scope`**, `internal/gatecli/cli.go:95` (base line, removed). The diff deletes the operator help sentence that says each tier's summary line shows slot wait as `wait` and run time as `wall`. That fact is unrelated to this task. Evidence: `git show fef889a3a -- internal/gatecli/cli.go` shows the line dropped in "shorten the gate test help to its size cap", and no `Pattern-Departure:` trailer explains it. The size cap forced some cut but not this one: the new `--tier0-base` wording could have been shortened instead. Fix: restore the line and get under the cap by trimming the text this task added.

Tool calls:
1. `git show fef889a3a` (stat and `cli.go` hunk) plus a grep for the removed sentence. My context showed the line's removal in the range diff but not which commit removed it or why.
