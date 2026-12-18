---
round: 2
focus:
  - "internal/boardcli/intakestart.go `intakeStart`: does the flood test count every untrusted open issue (each waiting one plus each left-out issue whose read is untrusted), named ones included, as the Goal's \"untrusted open issues\" asks, and do the flood outputs `waiting` and `waiting_summary` and the doc comments in intakestart.go, boardcli/doc.go and boardcli/intake.go agree with that count?"
  - "internal/intakeagent/agent.go `Prompt` and contracts/stencils/beam/beam-template-intake.md: does the start prompt name untrusted issues only by count and first numbers, with per-issue lines for trusted issues only, while `StartRequest.Issues` and the record keep every number?"
  - "internal/autonomyengine/intake.go `runIntake`: on the `!listing.OK` path, is `Intake.Flood` cleared when the refusal carries a listing, so a flood that follows a refused start is mailed again? Does a test row cover it?"
  - "docs/overview.md around :571 and :2716, and contracts/stencils/autonomy/autonomy-kind-intake.md line 7: do these texts match what the code prints below and above the threshold, and do they tell the orch what to report for issues named only by count?"
---

Round 2 reviews the fixes for the round 1 findings. The review covers the committed diff against the answer key.
