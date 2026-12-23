---
round: 1
focus:
  - "Does anything outside internal/testkit/tmuxrec still play the removed recording, including indirectly: a caller that builds the recording name, ranges over every embedded recording, or depends on how many there are?"
  - "Is anything left in internal/testkit/tmuxrec, in test or non-test files, that only the removed scenario used (helpers, fields, fake or replay behaviour, seams), and do the package's comments and docs still describe a scenario, a process ending or a world type that no longer exists?"
  - "The goal keeps the scenario if a test is planned that needs a pane whose process ends by itself: is there such a planned test in the repository's plans or docs?"
  - "What did the removed subtests check that no remaining test checks, such as a strand read as not live in the pane listing and in the status, and does any remaining test's name or comment still claim that coverage?"
  - "Does the commit message's Loosened-Check line and its account of what was removed match the diff and a search of the repository?"
---

Seed pass for a single commit that removes one tmuxrec scenario and its recording, and passes the session to scenarios in place of the former `world` struct.
