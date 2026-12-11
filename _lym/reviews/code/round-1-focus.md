---
round: 1
focus:
  - "internal/gatecli/green.go carriesOverInert and newestWholeAncestor (ranOnTreeOnly): does Finalize's gate key now carry only from an ancestor entry with RanOnTree, and can an entry a carry wrote (RanOnTree false) still be taken through any other path, such as the entry written for the current tree or a carried entry copying RanOnTree?"
  - "Scope against the answer key: the issue's Expected item 1 (the parent holds still while a Finalize gate runs, a landing queue or hold) is not visibly addressed in the diff, which changes only the inert carry (Expected item 2). Does the decision record or any commit message record that departure? The record's Scope, Decisions and Acceptance criteria sections are empty, so judge against the Goal text."
  - "internal/gatecli/green_integration_test.go: does the new test exercise the Finalize key over a parent that moved by inert files alone, and would it fail on the old code? Check that the edit to green_test.go and the removed line in internal/gatecore/green_test.go still check what their names say after ExactTreeOnly was dropped from InertCarryFacts."
  - "Consistency of doc.go, docs/dotnet-hub.md and the code comments in green.go: do the Green record paragraph, the exactTreeOnly field comment, openGreen and carriesOverInert comments agree with each other and with the behaviour, including the dotnet-hub.md claim that Finalize also carries over a fix that changed inert files alone? Check comment-convention compliance of the changed lines."
  - "internal/gatecli/scope.go diffBaseGroups passes false for ranOnTreeOnly under a guard that already skips exactTreeOnly: is that call site correct and still reachable as intended, and did every other caller of newestWholeAncestor get the new parameter?"
---

Seed focus from the diff stat and a read of the non-test diff; the decision record holds only the imported goal.
