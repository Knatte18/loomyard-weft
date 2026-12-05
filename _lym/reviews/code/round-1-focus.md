---
round: 1
focus:
  - "internal/kwinplace/arm.go ArmDesktop: does the stand-in branch (StandInAnchor, counted, fallback) match how the post-launch placement in flow.go builds the same plan, so both pick one target desktop for the same inputs?"
  - "internal/kwinplace/arm.go awaitParentBeforeLaunch: do the Flow copy with parentWait and parentAbsentWait set, and the deadline it passes to awaitParent in parentwait.go, bound the launch hold-back as the comments state; is the re-read snapshot after a settled wait consistent with the places it reads?"
  - "internal/kwinplace/arm.go error paths: a cancelled ctx and a failed Query return an error while a timed-out wait falls through to the stand-in; does the caller treat each as the doc comment says, and does the log name why when arming fails?"
  - "Decision record Goal: does the diff make the window open on its target desktop from the start every time and log why an arm fails; are the other causes it names (arm script title match, script lock, failed pre-launch checks) addressed or left out of scope?"
  - "internal/kwinplace/arm_test.go: do the three new cases each break on the code they pin, with wantArms values from literals; is the removed case AParentWhosePlaceIsNotKnownArmsNothing replaced rather than loosened?"
  - "Root-Cause trailer on 6e4485ebd: does it name a defect the diff removes in ArmDesktop, and does the commit body's before and after claim hold against the diff?"
  - "internal/kwinplace/doc.go and ArmDesktop doc comment: do they match the new behaviour, and do they avoid naming the tooling that wrote the change?"
---

The range holds one commit touching `arm.go`, `arm_test.go` and `doc.go` in `internal/kwinplace`.
The decision record carries only the board entry under `## Goal`; its other sections are empty, so the entry is the measuring stick.
