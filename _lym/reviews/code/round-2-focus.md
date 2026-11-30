---
round: 2
focus:
  - "internal/reedcli/retile_test.go, the TestOtherHubBoltDirsIn row for an unreadable record: does the test touch hubregistry's record only in the ways PATTERN-test-stand-ins allows, and would it fail if otherHubBoltDirsIn stopped answering nil on a read error?"
  - "internal/reedcli: placementRequest in placewindowchild.go and retileFlow in retile.go set OtherBoltDirs. Which tests would fail if either assignment were removed, and does any test that records a hub in the machine record disturb other tests of the package that read it?"
  - "internal/kwinplace/flow_test.go: does a test fail if placeLocked in flow.go read the other hubs' places before taking the placement lock, or once per request instead of at each locked query?"
  - "The doc comments on Regrid in internal/kwinplace/watch.go and on the OtherBoltDirs fields in internal/kwinplace/flow.go and internal/kwinplace/retile.go: do they match what the code does with other hubs' windows, including their zone index and a desktop holding no window of the hub?"
  - "_lym/landing/summary.md, the Tests section: does each claim about what a test pins hold against that test as it stands?"
---
