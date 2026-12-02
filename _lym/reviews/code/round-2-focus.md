---
round: 2
focus:
  - "internal/dobbyengine/intake.go and loop.go: where the recorded tick's end time is taken relative to landBeam, the prime's Tick hook and the loop's post-tick reads. Settle whether the gap rule measures from the end of the whole tick."
  - "internal/dobbyengine/intake.go readIntakeOutcomes: how the outcome word and each later word on a done-report line are classified, including backticked words and label words equal to an older entry's slug. Settle whether a failed or closed line is always read and a label is never counted as a fold."
  - "internal/dobbyengine/triage.go advanceTriage: which held-set rules run at every autonomy level and which only on a triage tick. Settle whether the code holds only what the amended board entry lists."
  - "internal/dobbyengine/intake_test.go: whether a test fails when the gap rule is deleted, and whether a failed post is driven so that the intake record stays and the seen set stays empty until a post succeeds. Settle whether the tests also respect the repository's test stand-in and test economy entries."
  - "internal/beamcli/dobbyintake.go: whether the bug label is named once through the existing constant, and what a failed chain read does to a note's place in the recorded bug notes."
---

Focus is on the fixes' new text and the sites they touch.
