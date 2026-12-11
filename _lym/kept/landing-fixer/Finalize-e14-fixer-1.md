verdict: fixed

## Parent changes

## Fixes

- `55d2a643c` areaengine: derive read on the strand identity records for the creel daemon inside an area. It fixes `internal/areacli` `TestArea/AwayFromAPaneSetsPresenceThroughTheSupervisor`. The hub's creel daemon runs inside the area, and the area's ruleset gave no access to the per-user `reed-identity` directory. So the branch's placement check could not list the records and refused the Slack relay's first creel read. The area now derives read on that directory, lists it as a host input no write grant may reach, and its start creates it. `TestRuleset` and the `geometryOfHub` fixture gain the new rule, and nothing was loosened. `lym gate test --tier 0,2 ./internal/areaengine ./internal/areacli` passed: 226 tests on the farm, and `TestArea` on this machine, including the failing subtest.
