```yaml
lens: code-correctness
outcome: reported
```

Function and branch list (case run, verdict):

1. `boardCriticalSectionRollingBack`, `raddleFiled` branch (`internal/boardengine/board.go:191-194`)
   - Case: `released` holds two slugs. `applyDraftRule` skips both. `stampReleases` stamps both, since `releases(_, existed=false, task)` with `Queued` true. `checkParkedReleases` passes because `unparkedParts` used the same after-state parks. Correct.
   - Case: `released` is empty because every part is parked. `applyDraftRule` drafts every part and `checkParkedReleases` finds no release. Correct.
   - `result = nil` reaches `boardWriteDraft` the same way as the old `nil, nil` return. Correct.
2. `FileRaddle` with `f.ReleaseParts` (`internal/boardengine/raddlefile.go:155-157`)
   - Case: a grouping project parked, one part (the new row's case). The part is excluded, stays draft, and the write passes. Correct.
   - Case: retry where the board holds every entry and the store write failed. The held branch returns `nil, nil`, so there is no released set. The first write's save already carried the releases, because `afterSave` runs after `store.Save`. Correct.
   - Case: a park set between the failed store write and the retry. Nothing re-releases, and nothing needs to. Correct.
3. `unparkedParts` (`raddlefile.go:225-235`)
   - Case: empty `parts` returns nil. Correct.
   - Case: a part whose project chain leads to a parked ancestor. `Parks.Of` walks the chain and the part is excluded. Correct.
4. `ReleaseRaddleParts` (`raddlefile.go:243-262`)
   - Case: nil slugs returns `noWrite`. Correct.
   - Case: an unknown slug is skipped, and a parked slug is skipped. Correct.
   - Case: a draft slug gets `Status = nil`. `applyDraftRule` keeps it nil (loaded task, after nil), `stampReleases` stamps it (loaded draft), and `checkParkedReleases` passes. Correct.
   - Case: a write-lock failure returns an error, the row halts, and a resume re-runs `finish`. Correct.
   - Case: a task someone set back to draft after the release, then a resume. It is re-released. This is finding F1.
5. `raddleFile.finish`, beam branch (`internal/loomshed/raddlefile.go:564-570`)
   - Case: `ReleaseParts` errors. The row halts with "release the filed tasks", and the resume reaches `finish` again through `filed == true`. Correct.
   - Case: empty `proposal.Parts`. Empty slugs, so no write. Correct.
   - Case: `finish` runs on every `Call` that reaches it, including each resume after a halt at notify or end_entry. That re-runs the release (F1).
6. `filing`, `ReleaseParts: proposal.Shape != ShapeBeam` (`raddlefile.go:443`)
   - Case: the tapestry, tasks and project shapes give true, and beam gives false. Correct.
7. `raddleFiledNotice` (`raddlefile.go:608`)
   - Case: the beam shape with a part parked. The text says "released, bar one under a park". Correct for both shapes once `finish` has run, because the notice is sent after the release. Correct.
8. loomcli `ReleaseParts` seam (`internal/loomcli/raddlewiring.go:263-269`)
   - Case: `openHubBoard` fails. The error is returned and the row halts. Correct.
9. loomcli `File` steps-warning comment (`raddlewiring.go:249-250`)
   - Case: a non-beam filing whose part body names a refused step. The write releases the part. The warning notice is sent after `FileRaddle` returns, and a failed notice is only logged. The parent's dobby may already have started the run, so "before their runs start" can no longer be met. This is finding F2.

Findings:

- **F1. LOW, design.** Location: `internal/loomshed/raddlefile.go:564-570`, with `internal/boardengine/raddlefile.go:243`.
  - Summary: A resume of a beam-shape Raddle-File row after a halt at notify or end_entry calls `ReleaseRaddleParts` again. That call releases any part someone set back to draft after the first release, so a deliberate hold is undone.
  - Evidence: `finish` runs the release unconditionally whenever `proposal.Shape == ShapeBeam` (`loomshed/raddlefile.go:564-570`). `ReleaseRaddleParts` releases every draft among the slugs (`boardengine/raddlefile.go:247-256`). No state mark records that the release already landed, whereas the notice has `NoticeSent`.
- **F2. MEDIUM, design.** Location: `internal/loomcli/raddlewiring.go:249-250`, with `internal/boardengine/raddlefile.go:155-157`.
  - Summary: A filed task whose body names a step a run's session is refused is released in the filing write. The steps warning goes to the parent only afterwards, and a notice that fails to send is only logged. The warning's way forward, to move the steps before the run starts, can no longer be relied on, and the changed comment claims the parent is told in time.
  - Evidence: `FileRaddle` returns the released set from inside the write (`raddlefile.go:155-157`). The notice loop runs after the save and logs on failure (`raddlewiring.go:253-260`). The warning text says "move them into the steps the operator or the hub orch takes before the run starts" (`internal/boardengine/outsidesteps.go:76-77`).

Tool calls:
1. grep for `Queued` in `internal/boardengine/queue.go`, and for beam create's handling of member status. My context lacked `Queued`'s definition, which `releases` uses. The beam create grep matched no files.

No throwaway repository created.
