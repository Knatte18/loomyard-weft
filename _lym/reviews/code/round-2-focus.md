---
round: 2
focus:
  - "internal/battencli/hubtemplates_integration_test.go: do copyHub and copyRegistered produce hubs only through hubforge, with no test hand-writing another module's records?"
  - "internal/battencli/dobbyruns_integration_test.go: does a row write a live pause record and assert DobbyRuns reads its coverage fields into the view?"
  - "internal/battencli/hubslots_test.go: does a tier0 row show the rig counting a run that holds a slot, so a rig that never lists the run fails?"
  - "Comments in hubtemplates_integration_test.go and teardownpush_integration_test.go, and the change description: do their claims about how many templates the serial tests copy match the tests that call hubforge.CopyHub?"
---

Focus entries cover the areas the round's fixes touch.
