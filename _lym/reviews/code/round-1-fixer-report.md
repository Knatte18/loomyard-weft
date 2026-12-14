---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Four changes from the proposal. Continued lines are joined instead of a lone backslash being dropped, since dropping it would warn on a continued call that names a package. Outside code a bare word holding a slash is kept as a path until the call names a ... pattern, since the proposed rule would drop internal/x. A fenced block is read as code like a code span, since the prose rule would cut a $PKG target. The value rule applies only after a flag that takes a value, since a boolean flag would otherwise swallow the next prose word."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1, F9 (`4b77adcf9`): `gatecli.RunAgentCallJudge` (new `internal/gatecli/calljudge.go`) replaces `internal/boardcli/gatecall.go` and logs a load failure once.
  `openHubBoard` in `internal/loomcli/raddlewiring.go` sets it on the raddle filing's board.
  The added import put `internal/boardcli/cli.go` over its length ratchet,
  so its layout-derived seams moved to `internal/boardcli/layoutseams.go` and the ratchet entry in `cmd/lym/filelength_test.go` is lowered.
  No test covers the raddle board's wiring.
- F3, F4 (`1cd077ce7`, `db2c8f7f1`): each warning kind is judged on its own, and `gateCallWords` trims a call's words.
  `internal/boardengine/renderbody.go` gained `openFenceAfter`, shared by the heading walk and the fenced-block check.
- F5 (`2b3f6cb53`), F6 (`8a43a27cf`), F7 (`8da365c3d`), F8 (`eff18ae52`, `b938b65dc`): the doc and skill text.
- `_lym/landing/summary.md` follows the changes above; `lym loom validate-description` passes.

## Red checks

All in `TestStepsWarningNamesAGateCallTheGateRefusesARun`, tier 0; each break was restored.

- `CallInProseWarns`, `FencedCallWithACommentWarns`: failed with no warning when the words were taken with `strings.Fields`.
- `KindNewToAnUnchangedBodyWarns`: failed with no warning when any prior line silenced the task.
- `ContinuedCallNamingAPackageIsSilent`: failed by warning when continued lines were not joined.
- `FencedCallNamingItsPackageByAVariableIsSilent`: failed by warning when fenced blocks were read as prose.
- `ProseWordAfterABooleanFlagWarns`: failed with no warning when any flag took the next word.
- `ProseWordWithASlashAfterAPatternWarns`: failed with no warning when every slashed word was a path.

## Self-check

- fix-code-correctness, MEDIUM, a boolean flag swallows the next prose word: fixed.
- fix-code-correctness, LOW, a slashed prose word clears the call, and a fenced placeholder target warns: fixed differently, as F4's reason says.
- fix-code-consistency, LOW, three result docs still name steps only: fixed.
- fix-proposal, MEDIUM, a fenced call naming its package by a variable or placeholder warns: fixed for fenced blocks.
  A `<package>` or `$PKG` written in running prose outside any code still ends the call and can warn; that part is left, as the warning refuses nothing.
- fix-proposal, LOW, a boolean flag swallows the next prose word: fixed, merged with the first line.

`gateValueFlags` in `internal/boardengine/outsidesteps.go` lists the verb's value flags by hand, and no test pins it to the command's flag set.

## Disputed

## Deferred

## Rulings
