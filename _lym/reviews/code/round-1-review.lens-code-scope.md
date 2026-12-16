```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry, and find changes no goal point asks for and goal points no change builds.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds two points, and the record has no `Added after Discussion` entries.
- **G1:** a config write blocked for about ten minutes on the records push lock, which the board's pusher held while it waited out a network failure. This is the defect to remove.
- **G2:** the fix is one of two ideas. Either the pusher holds the lock only around the push itself, or a config write commits without the lock and leaves the push to the pusher.

**Per change:**
- **C1** (`hubwide.go`, `newHubCommit`): drops the inline `bolt.Push` and `SettleOwedPush`, and starts the board pusher after a commit. Traces to G1 and G2, second idea. Every hub-wide config entry point goes through this one function: `setHubWide`, `editHubWide`, `menu` and `applyPreset`, by way of `resolveReal` → `newHubCommit` (configcli.go:926).
- **C2** (`hubwide.go`, `reconcileDefaultLayer`): the same change on the default-layer reconcile path. Traces to G1 and G2, second idea.
- **C3** (`hubwide.go`, the new `startBoardPusher` and its `logger` import): the shared helper C1 and C2 call. Forced by C1 and C2.
- **C4** (`preset.go`): removes the `PushFailedError` branch, the `unpushed` list, the `envelope` helper and the `notice` field. Forced by C1: the commit seam no longer returns a push error, so that branch could never run. The `fabricengine` and `errors` imports go with it.
- **C5** (`preset_test.go`): removes the failed-push row and the `wantNotice` check. Forced by C4, since it tested a path that no longer exists.
- **C6** (`doc.go`, the reconcile help text in `configcli.go`, and the comments on `hubCommitFunc`, `newHubCommit` and `reconcileDefaultLayer`): forced doc updates, because C1 and C2 make the old "pushes" wording stale.
- **C7** (`configcli_integration_test.go`, `assertBoardCommitUnpushed` and its calls at 427 and 637): the test for C1 and C2. Forced by the traced changes.

**Per decision:**
- G1 is built by C1 and C2, with C3 to C7 following from them.
- G2 is built by C1 and C2, which take the second idea and apply it at both sites in `internal/configcli` that pushed the Bolt checkout.
  Per-worktree module writes run `lym fabric sync`, which already commits and starts a detached pusher (`internal/fabriccli/weft_verbs.go:392-430`). That path never pushed inline, so no entry point is missed.

**Findings:** none. Every change traces to G1 and G2 or is forced by a traced change, and both goal points are built.

**Tool calls:**
1. Grep of `docs/research/area-trial-lyt-steps-4-7.md` for the trial's account of the blocked write, to confirm which push lock and pusher G1 means. My context did not hold that document.
2. Grep of `internal/fabriccli` for the `sync` verb, to find the per-worktree write path. My context did not show what `realSync` runs.
3. Read of `internal/fabriccli/weft_verbs.go:380-440`, to check whether `lym fabric sync` pushes inline. That decides whether a per-worktree config write is an entry point the diff missed.

I created no throwaway repositories.
