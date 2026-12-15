verdict: fixed

## Parent changes

- f073f2f54 (tenting state n/a, tenting switch in Reed): adds `HeaderFacts.TentingNotApplicable`, `checkTentingApplies` in `internal/hubview/actions.go`, the n/a branch in `templates/header.html`, a subtest in `server_test.go` and the state read in `internal/viewcli/header.go`. It touches the header's tenting switch only, not D12's Board writes or D14's Cost panels; consistent with the record, no fix needed.
- f073f2f54 and 13b212e45 in `docs/hub-view.md` and `docs/overview.md`: the tenting n/a lines and the farm release text sit beside D18's edits without overlap; `docs/overview.md` still lists `internal/hubview` and `internal/viewcli` and not `internal/boardserve`. No fix needed.
- 3f71fd290 (`planparser.CardPackages` skips a package the cards removed): agrees with the record's card 6 decisions; no fix needed.
- 13b212e45 and 5169fcf63 in `PATTERN.md`: the new `PATTERN-lym-release` entry and the longer `PATTERN-strand-broker` put the merged overview at 15731 bytes, past the 15564-byte headroom line. The arbiter's four decisions of 2026-12-15 settle this with cuts to `PATTERN-file-length`, `PATTERN-test-only-code`, `PATTERN-test-speed` and `PATTERN-research-preamble`; made in f3b26ab19.
- 5169fcf63, 5dfac8240, 80c38e671, e17e61378 and 13b212e45 outside the files above (farm, broker, tenter, fabric, reed, gate, deploy): none touches a package or doc the record changes; no finding.

## Fixes

- f3b26ab19: makes the four PATTERN.md overview cuts the record's arbiter decisions word, taking PATTERN.md from 15731 to 15558 bytes. `lym loom lint-pattern --base 3f71fd290` and `--base 90a3bca41` both pass, and tier1 (covering tier0) over hubview, viewcli, boardcli, boardengine, reportengine, runproc, viewconfig, hubboard, planparser and cmd/lym passed: 3525 tests, 0 failed.
