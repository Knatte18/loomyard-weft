---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed second assertion compared the autonomy file with AutonomyTableAt(stopclass.LevelOff). It now compares it with AutonomyTableAt(tt.level) in every row of the merged test, which covers the nil-seam off case and the halts and full rows, and the levels file is checked against AutonomyTable() in every row too."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

F6 is `decision`-class and sits with the parent; this report leaves it out.

## Changes

Commits, in order:

- `orchcli: fix F1, F2`.
  - F1: the Debug line in `keyOn` logs one `key` attribute, `configengine.KeyName(key.module, key.path)`.
  - F2: `internal/loomengine` exports `LoomModule` (renamed from `loomModule` across `config.go`, `keys.go`, `review.go`, `motif.go` and `codeprofile.go`) and the key paths `DiscussionReviewAskParentKey`, `CodeReviewAskParentKey` and `NotifyParentOnKey`, declared in `keys.go`.
  - `internal/driftengine` exports `ConfigModule` and `KeyJudgeAskParent`, with its `keynames.go` and `config_test.go` uses renamed.
  - `internal/loomcli`'s `parentseatwiring.go` and `rownotice.go` constants now point at the loomengine exports.
  - `internal/orchcli/rolerequests.go` drops `loomConfigModule` and `driftConfigModule` and builds `roleRequestKeys` from the exports.
  - `go vet` on the four packages was clean, and the tier0 gate passed for `orchcli`, `driftengine` and `loomcli`.
  - No import cycle: `go list -deps ./internal/driftengine` names no `orchcli`.
- `orchrole: fix F3`: `role-autonomy.md` Knock-offs says per level who posts a stall left open.
  - At `full` lym posts it after its chase.
  - At `off` or `halts` nobody posts it, so the orch relays it as a class 6 knock-off.
  - The `off` case came from the self-check, since the knock-off row reads `none` there too.
- `orchrole: fix F4`: the settle preamble names the causes it covers: the arbiter's own hand-on, cause `decision`, cause `stalemate`, a review loop out of rounds and a design call.
  - The bounce-budget bullet gets back its own `lym loom resume` after a goto.
  - The converged-Bouncer bullet gets back its `lym loom resume` after the accept.
- `pattern: fix F7`: `PATTERN-autonomy-table.md` names which file each renderer fills.
- `orchcli: fix F9`: the `settablePerTask` assertion is gone.
  - The test is renamed `TestRoleRequestKeys_NameARegisteredKeyForEveryRequest`, and its file header says it pins registered keys.
- `orchengine: fix F5, F8`: `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt` is folded into `TestRenderRoleFile_RendersWhatTheWorktreeHasActive`.
  - A `NilSeamsReadOffWithEveryRequest` row is added.
  - Every row runs the per-on-demand-file checks: heading, no `{{`, and named in the role when its request is on or it is no request's file.
  - The autonomy file is checked against `AutonomyTableAt(tt.level)` and the levels file against `AutonomyTable()` in every row.
  - A comment-wrap fix followed in a second commit, after `lym loom lint-comments` flagged the first comment.
  - The commit carries a `Loosened-Check:` line for the folded test, though nothing was removed.

Red-checks, each restored with `git diff` empty before the next step:

- `TestRenderRoleFile_RendersWhatTheWorktreeHasActive`, with `RenderRoleFile` filling both autonomy markers with the table's header line only.
  - All four rows failed at `prompt_test.go:201` (autonomy column) and `:208` (whole table).
- The same test, with the request condition in `RenderRoleFile` inverted.
  - The rows failed at `prompt_test.go:193` (named-file check).

The F9 change only removes an assertion and renames a test, so it needed no red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, MEDIUM: the F3 text left out `off`, where the knock-off row is also `none`. Fixed as proposed ("At `off` or `halts`"); the relay sentence already names it as the orch's own class 6 knock-off.
- fix-proposal, LOW: the F4 preamble was ambiguous for the two Bouncer bullets. Fixed by naming the covered causes in the preamble.

The lens reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`. Every fork returned a report.

## Disputed

None.

## Deferred

None. F6 is a `decision`-class finding held by the parent.

## Rulings

None reached me this round.
