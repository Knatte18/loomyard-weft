```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what it forces outside its own lines.

**Per change: the affected set I found, and whether it is covered**

- **`RenderRestartPromptFor` signature (now also returns `reread`).**
  - Callers: `internal/orchcli/start.go:936`, its only caller, is updated. Covered.
  - Tests: `start_test.go:1698` uses `RenderRestartPrompt` with the test's own `wantReread`, which is updated. `prompt_test.go:228-229,268` test `RenderRestartPrompt` only and need no change. Covered.
  - Docs: `orchengine/doc.go:35-38` is updated. Covered.
  - Stencil: the header comment of `contracts/stencils/orch/orch-template-restart.md` was not updated. Its pointer text still fits. LOW finding 2 below.
  - `prompt.go:255-258` (the `RenderRestartPrompt` doc) was not updated either. It is folded into finding 2.
- **`launchOrch` and `resumeOrch` return shapes.**
  - Callers: `relaunchStrand` at `start.go:866` is their only caller, and `launchOrch` is the only caller of `resumeOrch`. Covered.
  - Upstream: `relaunchOrch` is called from `watch.go:230` and `start_test.go:880`, and its signature did not change. Covered.
- **New `State` fields `role_reread_owed` and `role_reread_on_launch`.**
  - These are JSON bools, which an older file decodes as false, so the tolerant-records rule is met. Covered.
  - Writers: `relaunchStrand`, the three watcher helpers and `ResetForFreshLaunch`.
  - `adoptStrand` (`start.go:1038`) and `resetForOtherStrand` (`watcher.go:861`) go through `ResetForFreshLaunch`, which keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`. That matches its updated doc at `state.go:500-503`. Covered.
  - `resumecontext.go` reads `PendingResume` only, so it is unaffected. Covered.
- **New owe and settle points in the watcher.**
  - Docs: the `State` field comments at `state.go:168-176` and `orchengine/doc.go:36-38` describe them. Both say only a turn end clears the flag, but the hook-delivery branch also clears it. LOW finding 1 below.
- **`soleOrchStrand` moved to `status.go`.**
  - Same package. Callers at `start.go:672,821` and `moveaccount.go:151` still resolve. Covered.
- **`storeReading` moved to `state.go`.**
  - Same package. Callers at `watcher.go:309,1015,1425` and `watcher_compact.go:189` still resolve. Covered.
- **File-length ratchet (`cmd/lym/filelength_test.go:49-50`).**
  - The new entries, 1041 and 1458, match `wc -l` of `start.go` and `watcher.go`. Both files are still listed above the 1000 cap, which the rule allows. Covered.
- **Commit message.**
  - The `Root-Cause:` trailer names the defect the diff removes: the file-time and `LaunchedAt` derivation that the next launch moves. Covered.
  - The claims about the moves and the length drops hold. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the changed tests only add assertions. Covered.
- **Declared PATTERN changes.** None are declared, so nothing is checked.
- **Rule docs.** No `pattern/` background describes the orch restart pointer or these `State` fields. Nothing is stale.

**Findings**

1. **LOW · consistency** · `internal/orchengine/state.go:171-172`, also `internal/orchengine/doc.go:38`
   - Both say "Only a turn end showing that the session read a pointer naming the role clears it".
   - But `typeReloadStep` clears the flag when the session-start hook delivers the pointer, before any turn end (`watcher.go:1319-1322`, `settleRoleReread` on the `hookDelivered` branch).
   - The commit message and `summary.md` do list hook delivery. The two doc comments contradict them and the code.
2. **LOW · consistency** · `contracts/stencils/orch/orch-template-restart.md:5`, also `internal/orchengine/prompt.go:258`
   - The stencil header still says the reread marker is "set only when a role file was modified after the session's launch or the session may have lost the role from its context".
   - The diff now also sets it for a reread owed by an earlier launch whose pointer went unread. In that case the role may have changed before the current `LaunchedAt`, and the session never lost it from context, because it never read it.
   - The `RenderRestartPrompt` doc ("Reread is for a role changed after the session's launch, or one the session may no longer hold") has the same narrower wording.
   - The rendered pointer text itself ("changed, or left your context, since you last read it") stays accurate.

**Tool calls**
- Grepped callers of the changed and moved symbols, the docs and specs that mention the restart pointer or `LaunchedAt`, and read the restart stencil. The manifest had none of the callers outside `start.go` and `watcher.go`, nor the stencil text.
- Grepped `.md` files repo-wide for `launched_at`, the reread lines in both packages' `doc.go`, and the test callers of `RenderRestartPrompt`. This was to find the docs and tests asserting the changed output, which the manifest lacked.
- Read the role-file section of `orchcli/doc.go` and searched the hub specs for restart-pointer wording. This was to confirm no package doc or spec left outside the diff goes stale.

I created no throwaway repository.
