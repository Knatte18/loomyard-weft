```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked the fix's new claims about the code against this worktree's HEAD.

Claims checked and found to hold:
- `spawnPass` starts a `lym batten run <slug>` child (`internal/beamcli/dobbydeps.go:1134`).
- `--continue-pass` and `--no-reopen` are hidden flags in `internal/battencli/cli.go:278-283` and `:527`.
- `runAside` is `Aside{ShedPause: true}` (`internal/battencli/arm.go:629`).
- `--continue-pass`'s check reads `dobbyengine.ReadState` and refuses a run the dobby state does not name (`arm.go:613-620`).
- `childStartArgs` builds the inner `lym loom start --no-wait` (`internal/battencli/wire.go:510-511`).
- That child's `refuseRestart` runs the act check, and `hubRunVerdict` sets aside `ShedPause` only (`internal/loomcli/ownercheck.go:107-114`, `:157-166`).
- `parentMergeTip` returns the upstream tip by default (`internal/landingshed/parentalign.go:242-273`).
- `awaitCaptureEnd` waits until the capture lock reads free (`internal/driftengine/wait.go:22`), and Drift-Await calls it before it reads the capture (`internal/driftengine/await.go:66-67`).
- The test rows "a fast-forward moves HEAD and stages nothing" and "merge.ff=false does not suppress a fast-forward" exist (`internal/gitrepo/merge_integration_test.go:290`, `:296`).

Findings:

1. MEDIUM. Changed text: D5 step 3, the second way forward ("for commits B forked from that the local parent holds and its upstream lacks, an owed landing tip: the owed push's way forward as `fabricengine.FailedPushWayForward` words it from that push's own record").
   Summary: the record assumes every such commit is an owed landing tip, but a local parent can also be ahead with commits that have no failed-push record. For those commits the refusal has no record to word a way forward from, so the step cannot be carried out.
   Evidence: in `parentMergeTip`, the `ParentAhead` case returns `tips.Upstream` whenever the parent is not ahead by owed tips alone (`parentalign.go:260-269`, `if !owed { return tips.Upstream ... }`). The same happens when `takeOwedLocal` is false, and Finalize is the only caller that computes it (`internal/landingshed/finalize.go:439`). So B can fork from an operator's unpushed commit on the local parent. HEAD is then not an ancestor of the upstream tip, and no `fabriclayout.FailedPush` exists for `FailedPushWayForward` to read. The refusal needs a third case, or a way forward that does not depend on a push record, such as pushing the parent or moving the run with a goto.

2. MEDIUM. Changed text: D6, "`lym batten run` without the flag and `lym loom resume` set nothing aside, so a hand run of a parked run is refused with that way forward."
   Summary: the sentence says both verbs set nothing aside, but both set aside a shed pause. The old wording, "do not", was about `Park` only.
   Evidence: batten's check uses `runAside = runfsm.Aside{ShedPause: true}` (`internal/battencli/arm.go:629`), and loom's uses `runfsm.Aside{ShedPause: true}` (`internal/loomcli/ownercheck.go:166`). The sentence should say that neither sets `Park` aside.

3. LOW. Changed text: D5 step 4, "The row starts the capture as Drift-Baseline does, a detached child that holds the capture lock and is left running."
   Summary: the sentence says the capture always runs as a detached child, but Drift-Baseline sometimes runs it inside its own process.
   Evidence: the `DriftBaseline.Call` doc says "when a detached start is refused breakaway, the capture runs in this process" (`internal/driftengine/baseline.go:42-46`). The claim holds for the usual path only. The wait-then-read order still holds in both cases.

Calls:
- I read `parentMergeTip`'s owed-local path and its callers (`internal/landingshed/parentalign.go:225-310`, plus a grep for `takeOwedLocal`). My context showed only lines 250-280, without the function's doc or the final local-tip return.
