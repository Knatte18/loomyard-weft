```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its siblings, docs, callers and tests (lens fix-code-consistency).

**Sets left unchecked:** F6. I did not rerun the search for changed tests that the last verify call left unrun. The F1, F2, F3, F4, F7, F8 and F9 searches showed no member missed beyond those below.

**Findings**

1. **LOW**: `internal/tendercli/cli.go:1`, a sibling of F9. The file header still lists "pause, resume, revive, status and reap verbs" and omits `held`. `cli.go:192` and `:204` include it, as do `docs/overview.md:450` and the line F9 changed (`:1135`).
2. **LOW**: `internal/dobbyengine/loop.go`, the `Deps.RestorePaused` comment changed for F4. It says false is for "a session it leaves as it is, one with a live agent". A session with an open paused window also returns false (`pausedWindowNeededLocked`). The changed `doc.go` bullet and `restorePausedRun`'s comment both name both cases.
3. **LOW**: `docs/overview.md:1146` and `:2304` (the latter added for F9). Both tie the restore to a hub start only. After F1 a dobby re-exec restores too, and reopens the terminal. `dobbyengine/doc.go` and `_lym/landing/summary.md` now say so.

Tool calls:
- `git grep` for restore and hub-start texts: failed on the `:!_lym` pathspec, so it read nothing.
- `git grep` for keep-viewer texts: failed the same way.
- `git grep` for tender verb lists and held-line texts: failed the same way.
- `git grep` for restore and hub-start texts across the repo: my context held only the files the fix touched.
- `git grep` for viewer-movement texts across the repo: needed to find F2 and F7 siblings outside the files already read.
- `git grep` for tender verb lists and held-line texts: needed to find F8 and F9 siblings.
