---
round: 1
entries:
  - key: goto-resume-wording-duplicated-literal
    status: closed
    finding: F1
    reason: "8222804f9 deletes gotoResumeWayForward, its five uses call gotoResumeStep(finalizeName), which drops the leading 'run ', and verdict passes 'run '+gotoResumeStep(producer), so the wording has one source and the texts are unchanged"
---
