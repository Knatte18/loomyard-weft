```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covered every member of each set a finding's premise names (fix-affected-set lens).

**Findings left unchecked:** none of the set-premise findings. I reran searches for F6, F13, F12, F7, F10, F1 and F11, and judged F2 and F9 from context alone. F3–F5, F8 and F14–F16 each name a single site, so I did not search for more.

**MEDIUM: the F6 fix in `internal/beamcli/dobbydeps.go` (`tickBoard`) still leaves a board read per run in each tick, through `beam.autonomy`**
- Only `LandNotice` and `RunWatch.Level` go through the cached reading.
- `Runs` and `RunsOf` still call `autonomy.level(run.Slug)` for every listed run (`dobbydeps.go:479`, `:486`).
- `severeDeps.Level` calls `autonomy.readLevel(run)` for every run (`:1091`), and each mail stamp calls it again (`:437`, `:554`, `:570`, `:1100`).
- All of these go through `runAutonomyStamps.readLevel` (`:172`), then `hubgeom.AutonomyWithRefusal`, then `TaskSettingChain` (`autonomy.go:55`), which calls `boardengine.ReadTasks` on every call.
- This branch made the chain read the board, so F6's premise ("a tick reads the board up to twice per run", against one board read per tick) still holds for this key.
- The new change-description line is accurate as written, since it names only `land_notice` and `run_watch`.

**LOW: the F13 rewording missed sites with the same "from the worktree up" wording it replaced elsewhere**
- `pattern/PATTERN-landing.md:43` says "as the per-task lookup reads it from the landing run's worktree up". The twin sentence in `docs/overview.md` was reworded.
- `internal/beamcli/doc.go:60` says "found by the per-task lookup from the beam's own worktree up, as for any run". The twin comment at `beamcli/deps.go:416` was reworded.
- `internal/hubgeom/beammodes.go:113` and `:132` say "from the prime's worktree up" and "from its worktree up". The `readTaskSettings` comment at `:120` also says "from the worktree of the beam slug up".
- `internal/boardengine/beammodes.go:22` says "read from the prime's worktree up". This is harmless for the prime, which is the end of the chain.

I found nothing missed for F1, F7, F10, F11 or F12:
- No "start the worktree's run" way forward is left.
- No text still describes the `account:` entry-cell line.
- Both docs that give the absent-beam way forward carry the added beam-head sentence.
- The account doc names neither pins nor weights.

Tool calls, each for something my context lacked:
1. Grep for `TaskSettingChain` and autonomy call sites: the other per-run board readers a tick reaches (F6).
2. Grep for old-chain wording across code, docs and patterns: a rerun of F13's search with wider phrasing.
3. Grep for pins and weights, `account:` line text and absent-beam way-forward text: the F12, F7 and F10 twins.
4. Grep for adopt and account descriptions: any other site stating the old F1 or F11 behaviour.

I created no throwaway repository.
