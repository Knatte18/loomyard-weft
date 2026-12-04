---
round: 1
focus:
  - "internal/gatecli/farmattempt.go toolchainCrash: does the marker plus frame match misclassify a real failure of the code under test, such as a test binary whose panic output or a failing test's log quotes a compiler frame, or a build error that prints a path under cmd/compile? Check each guard in the early return against what a failing build run's record holds."
  - "internal/gatecli/farmattempt.go runFarmAttempt call site: is toolchainCrash reached for every farm result that can hold the crash, including a failed build step, and does marking noVerdict here route through farmRerunCause so the tier reruns on this machine once and the rerun result is the one judged, with no double count or lost record?"
  - "internal/gatecli/farmattempt.go markToolchainCrash: are the line, the log, causes, noVerdict, Outcome and ToolchainCrash set consistently with how the other no-verdict paths (noVerdictResult, runner crash) set them, and is the machine name always non-empty in the line and the record Host?"
  - "internal/gatecli/report.go and internal/gateslot/runlog.go: does toolchain_crashes in the report row and the new omitempty RunRecord field stay compatible with older records and with other readers of the record or report format, and does the doc text in doc.go, farmdoc.go and the gateslot doc.go match the behaviour the diff lands?"
  - "Scope against the board entry in the decision record: it asks to recognise a toolchain crash, retry or report it as infrastructure distinct from a test or build failure, and record which machine faulted; does the diff cover all three, and does it add anything the entry does not license? Also check the Root-Cause trailer names the defect the fix removes."
  - "Tests in internal/gatecli/farmattempt_test.go and report_test.go: test economy per the rubric, namely duplicates of existing coverage, tautological expectations, and any assertion or limit of an existing test that report_test.go changes and loosens without a Loosened-Check trailer."
---

Seeded from the decision record's board entry and the committed diff of the single commit in range.
