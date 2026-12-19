```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1 and F2.

**Findings**

- **LOW**, `internal/ideengine/workspacefile_integration_test.go`, doc of `TestFabricVerbsRegenerateTheWorkspaceFiles`: the unchanged sentence "Each step builds on the hub the steps before it left, so a failed step ends the test." is no longer true of the new first step.
  The clone check runs as a plain `t.Run` with its result ignored, over its own hub.
  A failure there does not end the test, and no later step builds on what it leaves.
  Wording such as "Each later step builds on…" would hold.

I found no other correctness problem. I traced these cases without running anything:

- **Builder restore order:** the clone subtest's LIFO cleanups restore `nil` first, then the outer `&Workspace`, so the steps that follow still have the builder installed, including when the subtest stops in `t.Fatalf`.
- **Shared hub:** the clone check works on its own hub, so `h` starts the `Add` step with no workspace file, as before.
- **Ungated anchor groups:** a failed `RepoRootAnchor` step now returns only from that closure, and `SubdirectoryAnchor` builds its own hub. `CodeLauncher` is restored by cleanup.
- **F1 doc:** by that step the origin record has been removed, so `isBeam` returns false and `Spawn` launches the pair's anchor folder, as the comment says.

Tool calls: none. No throwaway repository created.
