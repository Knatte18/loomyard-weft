```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed. I found one problem, with F1.

**MEDIUM: at `halts`, a forgotten draft without `operator_release` may never reach the operator.**

- **Changed text:** `contracts/stencils/autonomy/autonomy-kind-notice.md`, "Where the row or the line leaves the release to the operator, leave it to them." This goes with the new way-forward text in `actionNoticeLine` (`internal/dobbyengine/actionreports.go`).
- **Case:** the level is `halts`, the script has no `operator_release`, and the draft's waits are all done. The `release-draft` row gives the release to the operator.
- **What the operator gets:** nothing from the dobby. `tellAction` presets `Operator: ... || !report.OperatorRelease`, so no knock-off goes out.
- **What the orch gets:** one notice, told once. `KindNotice` takes the info frame (`verdictOf` in `internal/relayengine/item.go`), which says "It asks you to settle nothing, and it gives you no step". The stencil then says to leave the release to the operator, and nothing tells the orch to mention the draft to them.
- **Effect:** before the fix, the orch released the draft, which broke the settlement table. After it, the draft and everything waiting on it can sit unnoticed. D8 in `_lym/discussion/decision-record.md` says the line exists "so that a forgotten release does not hold tasks in silence".
- **Sound change:** have the stencil tell the orch to name the waiting draft in its next report to the operator when the release is theirs. Adding a knock-off instead would go against D8, which limits knock-offs to `operator_release` scripts.

I built no breaking case for F2 to F9.

Further tool calls, each for something my context lacked:
1. Read `autonomy-verdict-orch.md`, parts of `relayengine/item.go` and `relayer.go`, and grepped `beamcli` for the notice kind: I had not seen how a notice line is framed.
2. Grepped `contracts`, `stopclass/actions.go` and `_lym` for the release and draft wording: I needed to find D8.
3. Read `autonomy-verdict-info.md`, `verdictOf` and `instructionOf`, and the D8 section: none of these were in my context.

I created no throwaway repositories and changed no files.
