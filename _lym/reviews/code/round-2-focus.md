---
round: 2
focus:
  - "Which call site made the creel daemon's `/proc/<n>/cgroup` reads in the survey's walk inside a closed area (docs/research/area-outside-needs-survey.md, raw traces under `surveyRawDir` in internal/areacli/survey_linux_test.go)? Check that the evidence in the diff, the `Root-Cause:` trailer and the change description at _lym/landing/summary.md ties those reads to the loop the change cuts, given that the rig in internal/areacli/area_test.go `newAreaRig` has its own state directory."
  - "How many process scans does one operation make in the Slack relay's `liveHubGeometries` (internal/slackcli/wiring.go) through `hubgeom.SlackGeometryOf` and `areaStanding`, and in the creel daemon's receive and outbound paths (internal/creelengine/receive.go, outbound.go) through `hubDirectory` (internal/creelcli/hubdirectory.go)? Compare with the board entry's ask and with what the change description claims."
  - "Would a test fail if `Live`, `Record`, `RecordArea` or `findAreaHub` in internal/hubregistry went back to one area judge per hub?"
  - "Do the claims about fewer cgroup reads in _lym/landing/summary.md, docs/research/area-outside-needs-survey.md and docs/research/README.md match what the code does and what was measured, and does the `**Blast radius:**` line cover everything the area-hub judgement feeds?"
---
