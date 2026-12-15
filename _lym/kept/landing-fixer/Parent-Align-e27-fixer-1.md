verdict: escalate

## Parent changes

- f073f2f54 (tenting state n/a, tenting switch in Reed): adds `HeaderFacts.TentingNotApplicable`, `checkTentingApplies` in `internal/hubview/actions.go`, the n/a branch in `templates/header.html`, a `TentingWriteInStateNotApplicable` subtest in `server_test.go` and the state read in `internal/viewcli/header.go`. Consistent with the record: it touches the header's tenting switch, not D12's Board writes or D14's Cost panels, and the merged hubview, viewcli and boardcli build, vet and pass tier0 and tier1.
- f073f2f54 and 13b212e45 in `docs/hub-view.md` and `docs/overview.md`: the tenting n/a lines and the farm release swap text. They sit beside D18's edits without overlap; `docs/overview.md` still lists `internal/hubview` and `internal/viewcli` and no longer `internal/boardserve`.
- 3f71fd290 (`planparser.CardPackages` skips a package the cards removed): agrees with the record's card 6 decisions, which also make `internal/boardserve` delete-only; no change needed.
- 13b212e45 and 5169fcf63 in `PATTERN.md`: add the `PATTERN-lym-release` entry and lengthen `PATTERN-strand-broker`. This conflicts with the record's PATTERN changes; see Conflict.
- 5169fcf63, 5dfac8240, 80c38e671, e17e61378 and 13b212e45 outside PATTERN.md and the files above (farm, broker, tenter, fabric, reed, gate, deploy): none touches a package or doc the record changes; no finding.

## Fixes

## Conflict

The parent's new `PATTERN-lym-release` entry, with its longer `PATTERN-strand-broker` entry, conflicts with the record's PATTERN changes: `PATTERN-hub-view` as the record words it, and the two cuts to `PATTERN-test-stand-ins` and `PATTERN-test-isolation` added after Discussion so that line would fit.
Before the merge each side stayed under the 15564-byte headroom line: the task branch was at 15561 bytes and the parent at 15563, from a base of 15393.
The merged PATTERN.md is 15731 bytes. That is under the 16384-byte hard cap, but `lym loom lint-pattern` fails from either base, the new merge base 3f71fd290 or the aligned tip 90a3bca: "overview grew to 15731 bytes from 15563, past the 15564-byte headroom line; cut 167 bytes".
`lym gate test` lints only the working tree against HEAD, so it passes (tier0 and tier1 over hubview, viewcli, boardcli, boardengine, reportengine, runproc, viewconfig, hubboard, pattern and cmd/lym all pass).
The verify gate does run the headroom lint from the merge base, and it would refuse the branch.
Clearing the finding needs another 167 bytes cut. The record fixes the wording of the three entries it touches, and it permits no cut to any other entry.
The parent can settle this in one of three ways:
record further cuts of at least 167 bytes from named entries, with their detail moving to the background files;
reword one of the record's fixed entries;
or rule that the finding is no fault, since the merged tree answers only to the hard cap and neither side breached the line alone.
