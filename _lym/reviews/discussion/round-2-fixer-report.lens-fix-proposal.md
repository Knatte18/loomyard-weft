```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the proposals carried out for F10, F12, F13, F14, F15 and F16.

1. **MEDIUM.** Changed text: D4's `stencilpins` step bullet, "drops the run's status file and enters through `lym loom step`, whose bootstrap seeds and writes the pins before reed Up refuses".
   Summary: the proposal never says where in `TestLoomVerbsOverABadReedPair` the step sits, and appended at the end it writes no pins.
   Evidence: the flow's last step is "step refuses a seed of the wrong parent with the unseeded kind" (`internal/loomcli/smoke_prebootstrap_integration_test.go:373-385`). It leaves a seed whose `parent=wrong-branch` stays on disk. A `lym loom step` after it refuses with the unseeded kind, before `loomshed.Seed` and `writeStencilPins` run (`internal/loomcli/sharedbootstrap.go:149-176`). The step therefore needs a stated place before that step, or a reseed of its own. The heal step got a place ("right after the step that refuses with the bootstrap kind at reed Up"); its twin did not.
2. **LOW.** Changed text: the D2 criteria, with "the table reaches every branch" and "reaches every branch, the catch-all run error included" removed per F15.
   Summary: D5 still promises that `burlerengine`'s branches over the run error "stay tested as rows of D2's function", and the criteria no longer ask for those rows.
   Evidence: D5 Deleted reads "the shuttle's own classification of a session ... in `burlerengine`, whose own branches over the run error stay tested as rows of D2's function". After F13, the D4 `burlerengine` engine flow reaches the run-error classification, not a row. D5's clause should name the flow, or say rows only where a case broke before or guards run state.

No further finding. F14's pin holds: the `package_costs` loop at `report.go:328-333` sits inside the per-record loop that `reportKeeps` filters at 269-270. F12's and F13's claims match `drivewiring.go:207`, `prepush.go:207`, `wiring.go:960`, `fix.go:357-381` and `cluster.go:940-969`.

I created no throwaway repositories.

Further tool calls:
- One Bash call read `internal/gatecli/report.go:296-326`, to see whether the `package_costs` loop sits under the slug filter; my context held only lines 172-180, 265-272 and 325-335.
- One Bash call read `internal/loomcli/smoke_prebootstrap_integration_test.go:360-400`, to see the state the flow's last step leaves; my context held only the step names.
