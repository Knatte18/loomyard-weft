---
round: 2
focus:
  - "Check docs/reference/claude-accounts.md, in the Admission, Order and Settings sections: does every claude.pacing config key appear in full as `<module>.<dotted path>`, with no bare `horizon`, `rate_span`, `minimum_active_time`, `fallback_cap`, `enabled` or `weights`?"
  - "Check internal/shuttleengine/claudeengine/accountverbs.go against forecast.go, which declares fiveHourWindow and sevenDayWindow: does any production file in the package still spell \"five_hour\" or \"seven_day\" as a literal?"
  - "Check claudeengine.go, command.go and sessionledger.go: does any launch path in the diff write a reservation, when the answer key licenses only the reservation record and its count in the burn?"
  - "Check the doc comments and prose that describe the account pick (SwitchAccount in accountswitch.go, AccountAuto in beamsetting.go, the beam.account comment in dobbyengine/template.yaml, docs/overview.md's beam status passages): does any still describe the removed pick of the account whose quota would go unused first?"
  - "Check beamcli's doc.go and the beam status help text in cli.go: do they state what beam status now writes, given that it reads the account overview?"
---

Focus entries name where to look; none caps severity or states a verdict.
