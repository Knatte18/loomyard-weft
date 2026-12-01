```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the `addRecordedConfigDirs` fix (commit 2f817e61b) for code correctness.

Findings:

1. **LOW** — stale count in the `knownConfigDirs` doc comment in `transcriptread.go`.
   - The comment still ends "An engine told no hub board directory reads the process's own CLAUDE_CONFIG_DIR in place of the first three kinds."
   - The fix added a source to the list above it, so the account-derived kinds are now registered, retired, recorded and the entry's number.
   - The `Board == ""` branch in `knownConfigDirs` skips all four, so "first three" is wrong.
   - Evidence: the doc lists four kinds before "They also include the env module's CLAUDE_CONFIG_DIR", and the sentence names three.
   - Per the prose rule on perishable tallies, drop the number, for example "in place of the account-derived kinds".

2. **LOW** — `addRecordedConfigDirs` runs `shuttleengine.LoadConfig` and lists every run directory on each `knownConfigDirs` call.
   - Callers are `sessionProjectDir`, `LocateSessions` and `registryDirs`.
   - Two effects: `LoadConfig` also loads agents.yaml and re-emits its `poll_interval_ms` floor Warn on each call.
   - Each call also does `state.ReadJSON` with a lock path per run directory (`readLaunchedAccount` goes through `lockPathOf`).
   - I did not read `state.ReadJSON`, so I cannot say whether it creates lock files in kept run directories. This is unverified.
   - The result is right; the cost is repeated work and possible log noise.

Walkthrough, with no defect found:
- **Anchor identity** holds.
  - Hub: `fabricengine.ConfigDirs` sets `Anchor: l.AnchorPath()`, and `hubgeom` sets `reedGeom.AnchorPath: l.AnchorPath()`. The Runner and the engine therefore resolve the same run-directory root.
  - Standalone burler passes `Dirs{Anchor: res.StateDir}` with no Board, so it takes the `Board == ""` branch and never reaches the new code.
- **Missing root.** `ReadDir` returns `ErrNotExist`, so it returns silently.
- **Other `ReadDir` errors, or a `LoadConfig` error.** One Warn, then return, with the remaining sources still added.
- **Entries that are not run directories.**
  - Non-directories are skipped.
  - The manifests directory and a run directory with no `account.json` give `found == false`.
  - A damaged `account.json` is logged and skipped.
- **Order.** The call sits before the worktree-entry early returns, so it always runs.
- **Test.** The `TestLocateSessions` row failed with the call removed (`ids = []; want ["w.jsonl"]`, in the fixer's red-check), and it passes with the call restored. Its machine file holds no retired keys, so only the new source can find `w.jsonl`.
- **Callers.** No signature changed except the new exported `RunDirRoot`, a pure wrapper of `runDirRoot`.

Edge case, not a finding: an engine with `Board` set and an empty `Anchor` would resolve the root relative to the process's working directory. Production dirs always carry an anchor.

Tool calls: none; my context already held every file.
