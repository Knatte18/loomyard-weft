```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal point or Added-after-Discussion entry that asks for it. The answer key is the decision record alone.

**Per change → decision**

| Change (files) | Traces to |
|---|---|
| New kind block, `oneLine` for the why, `boardengine.RecordEvents`, `ConfigChangeDrafts` (`hubevents/event.go`, `record.go`, `configchange.go`, `doc.go`; `boardengine/events.go`) | Added "Shared hub event kind names"; Goal: D9's why is one line; the infrastructure every writer below needs |
| `lym config` set, unset and editor save on every layer, `--why`, `layerEvents` (`configcli/*.go`) | Goal: one event per changed key from configcli's set, unset and editor save |
| Walk, worktree, prime `beam.yaml` and carry events (`hubreconcile/walk.go`, `reinterpret.go`, `events.go`) | Goal: hubreconcile's walk and the dobby's reinterpretations at their call sites. The reinterpret functions run only through `configreg` or `hubreconcile`; `moveBeamDefaultsToPrime` runs inside `reconcileHubWide`'s write closure (`walk.go:290`). |
| `configengine` gains no import | Goal: configengine imports no hubevents. Built: `ChangedKeys` is called from `hubevents`. |
| `--why` and settle events on circling continue and accept, decision add and replace, loom resume, loom and batten goto, tender hold and lift, batten cancel (`loomcli/circling.go`, `decision.go`, `resume.go`, `events.go`, `cli.go`; `battencli/events.go`, `cli.go`, `cancelcmd.go`; `tendercli/*`) | Goal: the stop-settling verbs |
| Dobby events and `RunState.HaltEvent` (`dobbyengine/events.go`, `starts.go`, `landnotice.go`, `runnotice.go`, `stopstall.go`, `severe.go`, `intake.go`, `triage.go`, `state.go`, `loop.go`, `doc.go`) | Goal: dobby events |
| `dobbyEventRecorder` and `RecordEvents` wiring (`beamcli/dobbyevents.go`, `dobbydeps.go`) | Goal: "wired through beamcli's dobby deps" |
| `RecordSettlement` seam, `SettlementText`, `appendSettle` moved into `settle.go` (`sheddriver`; `loomcli/drivewiring.go`; `battencli/drive.go`) | Goal: settlements through `internal/sheddriver/settle.go` |
| Slack-post event and opening-words parse (`creelengine/slackpost.go`, `verbs.go`, `pool.go`, `server.go`, `doc.go`; `creelcli/cli.go`) | Goal: a creel post to `<shortname>:SLACK` |
| Triage rule, why section, class 2 sentence (`contracts/orchrole/role-autonomy.md`) | Goal: D7 whole |
| Glossary lines; board-policy Tasks exception (`heddleengine/glossary.md`, `board-policy.md`) | Goal: D12 whole. The Goal's Takes line allows heddle's shipped layer, and `plugins/ly/skills/board-policy` does not exist. |
| `scopedOrchNotice` extraction (`beamcli`); ratchet lowering (`cmd/lym/filelength_test.go`) | Forced by the traced dobbydeps and drive.go edits under `PATTERN-file-length`, a ratchet file only shrinks |
| `noticeOutcome` extraction (`loomcli/decision.go` into `events.go`) | Forced: it offsets the lines the traced decision-event edits add to `decision.go` |
| Background update (`pattern/PATTERN-hub-events.md`) | Forced: the traced config-event and why behaviour would leave the background stale |
| Package doc updates; seam import lists; `dispatch` and `runConfig` signature churn in tests; commit-position test updates (configcli, hubreconcile) | Forced by the traced changes |
| `hubevents_integration_test.go`, `events_test.go`, `slackpost_test.go`, sheddriver recorder assertions | Tests of the traced changes |
| `creelengine/peer_linux.go`: a pidfd `EINVAL` now reads as a reaped peer (commit `be35e1b89`) | **none** |

**Per decision → changes**

- Goal config-events point: configcli and hubreconcile changes above. Built.
- Goal stop-settling-verbs point: loomcli, battencli and tendercli changes. Built.
- Goal dobby-events point: dobbyengine and beamcli changes. Built.
- Goal sheddriver point: sheddriver and both driver wirings. Built.
- Goal Slack-post point: creelengine and creelcli changes. Built.
- Goal D7 point: `role-autonomy.md`. Built.
- Goal D12 point: `glossary.md` and heddle's `board-policy.md`. Built.
- Added F21 (D6 held set): no change in this diff. Nothing is owed here: D6 belongs to dobby-intake-triage, and the named bound, `triageGapFactor` times `max(idleCeiling, probe)`, already stands at the base (`internal/dobbyengine/triage.go:16-24` at 7c522b88).
- Added F22 (replay losses from a failed push and the catch-up pull): no change in this diff. Nothing is owed here: it amends the replay-loss bullet hub-event-record delivers. `AppendReplayLosses` callers already stand at the base in `battencli/catchup.go:179`, `boardengine/ownerset.go` and `boardengine/sync.go:62`, and the Goal delivers only "D9's bullets hub-event-record leaves".
- Added "Shared hub event kind names": built by the `hubevents/event.go` block.

**Findings**

1. MEDIUM, class `scope`, at `internal/creelengine/peer_linux.go:16-19,47-50,62-65`. Commit `be35e1b89` ("fix: refuse a reaped creel peer as exited when the kernel answers EINVAL for its pidfd") traces to no goal point or added entry. No traced change forces it, and the commit carries no `Pattern-Departure:` or `Root-Cause:` trailer. Evidence: `diff/008-internal-creelengine.diff` lines 379-422, and the commit body, which is empty of trailers (`git show --stat be35e1b89`). Fix: drop the commit from this branch and file the EINVAL behaviour as a board note or `lym selfreport create`. If the gate needs it on this branch, defer to the parent for a ruling.

Tool calls:
- `git grep` at the base for `AppendReplayLosses` and `triageGapFactor`, plus the callers of the dobbyengine reinterpret and hub-default functions: the manifest did not show whether F21 and F22 already stood at the base, nor who calls the dobby's config rewriters.
- grep of `hubreconcile/beamdefaults.go` and `walk.go`: to confirm that the hub-default move runs inside `reconcileHubWide`, which the manifest lacked.

I created no throwaway repositories.
