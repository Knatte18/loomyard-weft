---
round: 2
focus:
  - "In every test and helper the diff touches under internal/beamcli, internal/boardengine, internal/battencli and internal/fabric*, does each hub template copy come before any process-global seam install such as boardkit.InstallReplay, as pattern/PATTERN-test-isolation.md (Hub fixtures) requires, counting installs made by a parent test ahead of its subtests?"
  - "In TestPush_BoardReplay (internal/boardengine/pushreplay_integration_test.go) and TestReconcileOrigin_OwnedElsewhere (internal/boardengine/originreconcile_integration_test.go), does every subtest that reads the Bolt replay still install it, and does none read it before the install?"
  - "Do the file headers of the test files the diff changes, including internal/battencli/hubtemplates_integration_test.go and internal/beamcli/export_test.go, match what each file now holds and how its templates are built?"
---

The entries name the places to check in the text as it stands after this round's fixes.
