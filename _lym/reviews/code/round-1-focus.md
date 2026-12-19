---
round: 1
focus:
  - "D7 coverage: for the deleted tests, above all the tier2 files folded in cards 7-10 and 16-18 and the tier0 files cut in card 11, does each rule still sit in a table row or a kept flow subtest that asserts it? Include tests carrying `//testtiming:keep` and what each marker's reason names."
  - "Critical past faults: for each fault D7 lists, does the named surviving subtest or row still fail when the fault comes back? Check that the fold kept the setup that makes it able to fail, such as sibling names, separate hubs or keys, pid checks and whole session-set reads."
  - "Loosened checks: compare the assertions removed by the diff with what the kept tests assert, and with the `Loosened-Check` lines in the commit messages. Look both for undeclared loosenings and at whether the declared ones are permitted by D7, for example the retiring key of status."
  - "D8 figures in card 19's commit: is each after figure from an uncached run at the head, matched to its `tier_runs` entry, with reedengine's unchanged tier2 `tmux_servers` and `processes` and reedcli's higher tier2 counts explained by the diff? Check whether the shared rigs and flows share servers where D4 allows it."
  - "Extractions (cards 2-5 and 12): do the tmux calls, reads and their order, error handling and log output stay the same as before in the shell-window fix, strands-window choice, recorded-session classification and reedcli window, title and retile decisions? Do the card 1 sequence assertions pass unchanged across them?"
  - "D2 and D3 tables: does every listed decision have a table that is called from production and covers every outcome the deleted tests proved?"
  - "D4 and D5 sharing rules: in the new flow files, does any parallel subtest share a server, session, hub or process-global state (env, logger, install gate) in a way the record forbids? Do skips replacing build constraints keep the same platform coverage?"
  - "End shape: are the only test functions left in reedengine and reedcli of the admitted kinds, with one rig per package holding no test function and no unused helper or fixture? Does card 11's pattern of subtest bodies left in per-concern files square with D5's family rule?"
  - "Docs, guards and comments: do the test names and files cited in `internal/reedengine/doc.go`, `internal/reedcli/doc.go`, the `cmd/lym` guards, `internal/webstercli/cli_tmux_test.go`, other comments and the changed markdown files still exist and still describe what those tests do?"
---

Seed pass: no round has been judged yet. The focus follows the decision record and plan, plus the diff stat and commit messages; the diff itself has not been reviewed.
