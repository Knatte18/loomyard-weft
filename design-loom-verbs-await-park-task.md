# lym loom resume and lym loom start wait for the driver to park, with a no-wait option batten passes

`loom-verbs-await-park-task` · Task · feature, loom, batten · running · Code-Burler-Review

## Seen

The run of `stop-settlement-table` built only `internal/stopclass`: its decision record left this part of the bundled entry out, so it is not built. Its text from that entry follows.

Filed from the Sketch `self-healing-runs`.

Takes: D5 whole: the `shedrun.StartNotParkedKind` refusals in `internal/loomcli/resume.go` and `internal/loomcli/start.go`, the driver's wait record `sheddriver.ReadDriveWait` that push-retry-not-halt added, the keep-warm cap from `shuttleengines.KeepWarm`, `childSpawnError` in `internal/battencli/wire.go` and the `battenshed.ErrChildNotParked` retry in `internal/battenshed/innerrun.go`.
Delivers: Both verbs wait for the park, or for a run lock on a non-running run to be released, under the keep-warm cap, waking at most once a second with an injected clock; answer at once for a driver that keeps a wait record; refuse past the cap naming the retry; and refuse at once with the no-wait option, which batten passes on its child start and on every resume it runs, the resume of dobby-pause-lift-resume's lift pass among them.
Exports: Fixed for consumers: the `--no-wait` flag on `lym loom resume` and `lym loom start`.

The part changes these packages:

- internal/loomcli (about 420 changed lines)
- internal/battencli (about 60 changed lines)
- internal/battenshed (about 50 changed lines)

## Source of D3, D5 and D7

The decisions this entry names (D3, D5, D7) are in the decision record of the earlier self-healing-runs run: `git -C <hub>/loomyard-weft show archive/self-healing-runs/6ab80122505b:_lym/discussion/decision-record.md`.
Read them there before Discussion.
