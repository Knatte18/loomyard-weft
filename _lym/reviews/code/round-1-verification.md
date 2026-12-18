---
round: 1
entries:
  - key: idle-at-question-not-quiet
    status: closed
    finding: F1
    reason: "1ded63c9c, 0da85bbdf, 3ff1df9bf: fabric remove sets QuietAtQuestion, so driverChecksSkipped and the run-lock holder rule pass an agent idle at a question (atquestion.go, via shuttleengine.ReadSessionStates), with test rows."
---
