```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to a goal point of the decision record, then checked each goal point for a change that builds it.

**Decisions.** The decision record alone is the answer key, and its `## Goal` holds no `Added after Discussion` entries.
- **G1:** lym runs on a machine without Landlock ABI 9 as it does anywhere else, with no refusal, warning or extra step.
- **G2:** Tenting has three states, `on`, `off` and `n/a`. The operator sees the state where a session's state shows, such as Reed's status bar.
- **G3:** lym probes Landlock once per start and never starts tenter where it would not enforce.
- **G4:** No guard refuses a start for missing Landlock. `tentGuards` and the prime refusal apply only in state `on`.
- **G5:** For a live hub with `shuttle.tenting` on, `lym machine setup` reads the Landlock check as refused and exits non-zero where the kernel fails it. The report takes state `n/a` into account too.
- **G6:** Where tenting can be `on`, Reed has a switch between `on` and `off`. It writes `shuttle.tenting` in the hub's default layer, so the switch is hub-wide.
- **G7:** In state `n/a`, Reed's switch shows `n/a` and does nothing.
- **G8:** The hub view's tenting switch writes the same layer and gains the `n/a` state.

**Per change, the decision it traces to:**
- **C1** — the kernel probe `tenting.KernelEnforces`, asked once per process (`internal/tenting/tenting.go`) → G3.
- **C2** — `shuttleengine.TentingState` and `tenterSeams.state`, with launch, revival, code run, Go cache pre-creation and the switch-change restart gated on `on` (`tentingstate.go`, `tenter.go`, `tentingrestart.go`) → G1, G3, G4.
- **C3** — the `LandlockMissing` leniency removed from `checkStart` → forced by C2, since that path is no longer reachable; also traces to G4.
- **C4** — the dobby's tenter upkeep gated on `on`: policy watch, budget alerts, login renewal, keeping creel up (`beamcli/dobbyprime.go`) → G3 and G1.
- **C5** — the operator's `lym claude` launch gated on `on` (`claudecli/machine.go`) → G1, G3.
- **C6** — creel's `HubTenting`, the strand broker's `Facts.Tenting` and its `requireTenting` wording → forced by C2, so the "tenting on" readers agree.
- **C7** — machine setup: the item state `StateNotApplicable`, both kernel items read `n/a`, and `Complete` counts `n/a` as done → G5, but built differently from the record's text (finding 1).
- **C8** — Reed's switch: bar format and conditions, the state line the watchdog pushes, the click binding and its pinned line, `composeTentingClickCommand`, the hidden `lym shuttle tenting-set` verb and `hubgeom.SetTenting` → G2, G6, G7.
- **C9** — the hub view: the header template's `n/a` branch and `viewcli` setting `TentingNotApplicable` → G8 and G2.
- **C10** — `docs/overview.md` and the package `doc.go` edits (reedcli, reedengine, shuttleengine, shuttlecli, machinesetup) → forced by C2, C7 and C8.
- **C11** — `shuttlecli/keynames.go` `tentingName` → forced by C8.
- **C12** — test updates in reedengine, reedcli, shuttleengine, machinesetup, beamcli, claudecli and viewcli, plus commit 28ad6c76b's comment wrap → forced by C2, C7 and C8.

No change in the diff is unrequested scope. Treating non-Linux hosts as `n/a` fits the record's definition of `n/a` ("the kernel cannot enforce it").

**Per decision, the changes that build it:**
- G1: C2, C4, C5
- G2: C8, C9
- G3: C1, C2, C4, C5
- G4: C2, C3
- G5: C7, partly (finding 1)
- G6: C8
- G7: C8 (the bar has no click range in `n/a`; `setTentingFromClick` writes nothing there)
- G8: C9. The `n/a` refusal is in the template only, which the change description says openly; whether a write from a stale page matters is a correctness question, outside this lens.

**Findings**

1. **MEDIUM · decision · `internal/machinesetup/items.go:236-242`.** G5 is built in reverse of the record's text, and the parent should rule on it.
   - **What the record says:** for a live hub with the switch on, `lym machine setup` "reads the Landlock check as refused and exits non-zero where the kernel fails it. That report takes the state `n/a` into account too."
   - **What the diff does:** on such a kernel `kernelItems` sets both kernel items to `StateNotApplicable`, and `Complete` (`report.go:178`) counts that as complete, so the command exits zero. `TestReport`'s row "AKernelBelowTentersLandlockABIReadsNotApplicable" asserts `wantComplete: true`.
   - **Why it is the parent's call:** the change description records this as the writer's own reading in its Design decisions. No ruling or `Added after Discussion` entry settles it.
   - **Fix:** leave the code in place and defer the finding to the run's parent. The parent either rules that `n/a` replaces the refusal, or asks for the refusal and non-zero exit to stay with `n/a` shown beside them.
   - **Evidence:** `_lym/discussion/decision-record.md` `## Goal`, third paragraph; diff `internal/machinesetup/items.go` hunk @@ -228; `_lym/landing/summary.md` "Design decisions", second bullet.

Outside this lens: the C3 removal leaves `pattern/PATTERN-tent-git-writes.md:127` stale, and C9 leaves `docs/hub-view.md:154` stale. The affected-set lens owns these.

Tool calls: none. Throwaway repositories created: none.
