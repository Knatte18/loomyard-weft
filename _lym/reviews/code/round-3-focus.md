---
round: 3
focus:
  - "In internal/loomcli/parentpush_integration_test.go (TestParentPush_FlowOverOneHub), and in any Loosened-Check trailer in git log c771b88ee..HEAD, settle whether each of these parent push scenarios is now either tested or named in a trailer with its measured cause: a dropped landing under a newer one refused until rebased (droppedRefusal, reached from payOwedSteps' !alone branch and pushParent in internal/runpusher/parent.go); a removed pair whose dropped landing is not recorded again; a dropped run owned elsewhere reset and handed over (dropLanding); the SettleRefused hand-over of a run taken over on origin alone; and the beam's dropped-landing refusal with its lym fabric push step."
  - "For each parent push flow step added since commit 51ac32cfe, settle whether its assertions would fail if the runpusher code path it names were broken, for example whether the rebase refusal step really reaches droppedRefusal through a newer landing."
  - "In _lym/landing/summary.md, settle whether the Design decisions section's credit to TestDecideParentPush, and its list of restored and dropped scenarios, match what the test files now hold."
  - "In _lym/landing/summary.md's Measurements section, settle whether it carries out ruling arbiter-r1-713d11 in the decision record. The after figures must be taken at the branch's final commit, and that commit must be named instead of fa47543c2. 'run alone on this machine' must be reworded to match the gate status. The lines saying the after figures predate the restored parent push steps must be gone."
---

The focus covers the two keys still open: the parent push coverage gap, and the measurements ruling.
