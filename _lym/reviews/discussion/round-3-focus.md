---
round: 3
focus:
  - "D6 in _lym/discussion/decision-record.md (the t.Setenv steps, each its own serial top-level tier1 test of internal/loomcli at most 1 s): Go releases paused top-level parallel tests only after the last serial test returns, so the package's wall time is at least the serial sum plus its longest parallel test. Does D6 bound the summed --- PASS time of the serial top-level tier1 tests so it fits D1's 12 s beside D1's 6 s flow bound? Does D1's rationale state that floor? Are each serial test's times recorded now, with their load and commit, instead of left to an Open risks bullet that hands downstream a halt? Does any clause still claim the package pays their sum either way, when serial steps over one hub shape could share one test and one hub copy?"
  - "D1 and D11 in _lym/discussion/decision-record.md (the overlap and load rules for the gate calls that measure the bounds): a tier run record is written only after its run ends (internal/gatecli/run.go:865 calls gateslot.WriteRunRecord, internal/gateslot/runlog.go:236). Do the rules catch a gate run still live when the call reads the records? Do they apply to every call D1 and D11 prescribe, the -run alone calls included? Does D11 name both the overlap rule and the load rule for the tasks 1 and 2 call?"
---

Both entries carry what is still open; the round 1 keys this round resolved need no fresh look.
