```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (fix-code-correctness).

no findings

I traced these paths and found no wrong result or broken caller:
- **`placeUnsendable`:** cancelled call, over-cap request, unreadable file, `UnrestoredError` and `ErrRestoreElsewhere`.
- **`restoreProjects`:** success, cancellation, timeout and the kept failure.
- **`restoreProject` and `stampRestoreResult`:** lock file written, no assets file, project edited during the restore, and an unchanged assets file.
- **`errOverFrameCap`:** the message keeps the text `TestFarmDependencies` asserts.

The fix added no tests.

Outside this lens's findings, since the fix did not make it worse: under `UseArtifactsOutput`, a leftover `obj/project.assets.json` beside a project with no lock file still gets stamped as current. The old code stamped it too.

I made no further tool calls and created no throwaway repository.
