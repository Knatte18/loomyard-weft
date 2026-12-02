```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD (fix-claims lens).

**MEDIUM — Card 8, the `TestDispatchHubWideBoard` row: "makes no commit"**
- The test cannot assert this. The fake commit seam counts calls, not commits. `fakeHubCommit.commitFunc` does `f.calls++` before `write()` runs (`internal/configcli/configcli_test.go:57-63`), and `editHubWide` always calls `commit(...)` around `copyStagedToHub`.
- Every refused editor row in that table asserts `wantCommits: 1`. Two examples are "editor edit the strict load rejects leaves the file unchanged…" and "hub file changed while the editor was open…".
- As written, the new row would fail, or the implementer would have to guess. It should assert one commit-seam call whose write is refused, as its sibling rows do.

**MEDIUM — Card 7: "Every read of a module file in the same call goes through it: `reconcileSparseFile`, `reconcileBaseWorktreeFile` and `ReconcileHubWideAt`'s own read of a hub base file"**
- The code has other reads that skip `pending`. `reconcileSparseFile` builds its prune template with `templateUnderBase` → `configengine.TemplateUnder(dirs, spec)` (`internal/configsync/configsync.go:184-192`), which reads the base layer's file from disk.
- In a standalone `ReconcileAll` (`boardDir` empty), that base is the worktree file the pass rewrites. So the local turn's template still comes from the unmoved file on disk during a dry run.
- `ReconcileHubWideAt` also reads the prime's file through `primeConfig` (`configsync.go:456-460`), which bypasses `pending`.
- The "every read" claim is false. It needs narrowing to the reads named, or `templateUnderBase` needs adding to the reads that go through `pending`.

**LOW — Card 8: "A local-layer save needs no check here: Card 2's `ValidateLocal` refuses it before the file is written"**
- The local editor path writes first and checks afterwards. `configengine.Edit` runs `EditPath(path, "", edit)`, reads the saved file, runs `validateOverride`, and on refusal writes `previous` back or removes the file (`internal/configengine/edit.go:192-215`).
- The conclusion holds: the file ends as it was, and no check is needed in configcli. Only "before the file is written" is wrong; it should say the save is refused and the file restored.

**Claims checked and found to hold:**
- loomengine's dependencies hold neither runprofile nor configreg, so runprofile can import `loomengine.MotifModule` with no cycle.
- `plan.go` names `tapestry.plan.lenses` twice, at lines 16 and 19.
- loomcli's `seedLoomConfigWithFriction` is in `internal/loomcli/wiring_test.go` and writes a `discussion:` block into `loom.yaml`.
- `TestSpecFor_FillsRunIdentityForSelf` unmarshals `ConfigTemplate()` into `loomengine.Config`.
- `reconcileSparseFile` and `reconcileBaseWorktreeFile` are called only from `ReconcileAll` (`configsync.go:232,234,242`).
- `reconcileDefaultLayer` runs with `PruneUnknown: true` (`hubwide.go:200`).
- `editOne` sends the default layer to `editHubWide`.
- An `errHubFileLoad` refusal keeps the staging copy and names its path through `hubFileLoadRefusal`.
- `weaver` is registered per-worktree.
- The overview's tier0 sum is 2.3 s.
- No test reads the prose files Card 5 now owns.

No throwaway repositories created.

Tool calls:
1. Read configsync's file-read sites (`templateUnderBase`, `reconcileBaseWorktreeFile`, `reconcileSparseFile`, `ReconcileHubWideAt`): my context held only fragments, and I needed every read a call makes to check the `pending` claim.
2. Read `editLocal`, grepped `configengine.Edit`, and read `hubwide.go:190-205`: my context lacked the local editor path and `reconcileDefaultLayer`'s options.
3. Grepped tests for old key names and for reads of spec, overview or glossary files: this checked Card 5's "no test reads this prose" claim.
4. Grepped for `wantCommits` and the commit seams: my context lacked how `TestDispatchHubWideBoard` counts commits.
5. Read `edit.go:180-220` and the refused rows' `wantCommits`: this confirmed the local layer writes before it validates, and that refused rows assert one commit call.
