---
round: 1
focus:
  - "internal/gaterun/sourcekey.go and prebuild.go: does the source key cover everything the built binary depends on, so an unchanged key never returns a stale binary, and does an unreadable key fall back to a build?"
  - "internal/gatecli/green.go, detachrun.go, starttree.go: after a run the green record checks only HEAD's tree; does any path now record a pass for a tree the run did not test, and does the capped runner's reuse of the front's tree identity hold only when HEAD's tree matches?"
  - "Scope against the decision record: the repeated go vet stays and no after figures are taken; does the diff leave the vet alone, and does the committed research report and index state no after figure the record rules out?"
  - "Farm path (internal/farmserve/runner.go, gatecli farmroute): does the stamp taken from the caller's revision and modified flag match what a local build would carry?"
  - "Tests in prebuild_test.go, prebuild_integration_test.go, green_integration_test.go: does each guard the skipped build or the single git status read, without duplicating another test or computing its expected value as the code does?"
  - "Doc comments and docs (doc.go files, research README and report): do they name the tooling that wrote the change, and do they state the documented bound on an edit made during a run?"
---

Seed focus from the decision record's cut (items 1 and 2 land, item 3 dropped, no after figures) and the diff's 20 files.
