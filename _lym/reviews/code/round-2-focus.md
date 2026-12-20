---
round: 2
focus:
  - "internal/shuttleengine/tenter_test.go (paneLabel and the code-run label in TestTentAccount): do the expected labels stand independently of the formula in tenting.StartLabel, and would a test fail if StartLabel stopped trimming fabriclayout.HubSuffix from the hub directory name?"
  - "_lym/landing/summary.md, section ## Merge danger: reed stores each strand's resume line (internal/reedengine/state.go, key resumeCmd) and revival reads it through tenting.Unwrap, and the diff puts --label into that line. Does the stated door and its prose match what an older lym and tenter would do with such a stored line?"
  - "internal/tenting/startlabel.go (labelWords, StartLabel): the pane form '<hub>/'\"${LYM_STRAND_NAME}\" is expanded by the shell, while tenter v0.17.0 refuses a label over 256 bytes. Can a session start or revival produce a label over that limit?"
  - "internal/tenting/startlabel.go (StartLabel) against internal/dobbyengine/tenterbudget.go (foreign) and internal/hubgeom/dobbygeom.go (HubName): is the hub name formed the same way on both sides for every hub directory name, including ones with control characters or invalid UTF-8?"
  - "docs/overview.md, the sentence on the prime's dobby and the budget events of tenter's proxy: does it agree with docs/tenter-network.md, the dobbyengine package doc and the code on which events are sent, unlabelled ones included?"
  - "internal/dobbyengine/seam_enforcement_test.go and the commits touching it: does a Loosened-Check trailer state why adding internal/tenting to the import allowlist is sound?"
---

Round 1 did not converge. The entries name the sites a fix is expected to touch.
