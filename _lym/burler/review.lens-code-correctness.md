```yaml
lens: code-correctness
outcome: reported
```

**Task:** code-correctness lens over the diff's changed functions, branches and error paths. This was a read-through; I ran no code.

**List (function or branch: case run → result)**

- `heddleengine.Renderer.Passages`, `FileEntries`, `readPassages`: unknown engine, no targets → nil with no store read. Correct.
- `passagesOf`: entry on `agents-prompt` + `claude-prompt` → empty `Engine`; `claude-prompt` only → `claude`. Correct.
- `Show`: prompt target with engine `""` → same bytes. Correct.
- `cmd/lym` passage-reader closure: `Passages` succeeds, `FileEntries` fails → **finding 1**.
- `StandingPassages`: empty board, no reader, reader error → zero `Standing`. Correct.
- `WriteManifest`, `ReadManifest`, `Omitted`, `MissingItems`: absent record, corrupt record, omitted counterpart, same key on another channel. Correct.
- `copyManifest` and its `launch` call: absent record, corrupt record, `manifests` blocked by a file → warns or does nothing, and the run goes on. Correct.
- `sweepOrphans`, `findRunByStrand`: `manifests` directory only → skipped. The other run-root scans skip a directory with no `run.json`. Correct.
- `Claude.Prepare`, `claudeManifest`: interactive, fork, resume, skills and switched guards → candidates match the launch line and `settings.json`. Correct.
- `Claude.manifestInputsFor`: `FindRoot` returns an error for an unreadable `.git` file → **finding 2**.
- `Claude.manifestInputsFor`: `UserSetup` error → warns and lists no user-setup items. Codex refuses the same source error, so the verb still fails. Accepted.
- `directoriesDownTo` (both engines): `dir == root`, nested directory. Correct.
- `pluginSessionStartContexts`, `skillListing`: nil runner, unrun runner, no skills → fields set and no side effect before the runner call. Correct.
- `Codex.Prepare`, `codexManifest`, `manifestInputsFor`: interactive, batching off, unresolved skill, quoted passage, unmarked override. Correct.
- Codex omitted hooks file (empty `Plugin`): dropped, as card 4 asks. Not raised.
- `resolveUserSetup`: unrun reason → no warning; any other reason → warning. Correct.
- `passageItems`: slug naming. Correct.
- `build`, `New`, `NewWithSeams`, codex constructor: nil seams → defaults. Correct.
- `seatengine.Specs`, `FixReviewSeatTable`, `SeatTables`: table refused at start → refused; solo and fanned role names do not collide. Correct.
- `UnrunHooks`, `ConfiguredSandbox`, `PromptItems`, `Unmet`: directive absent → no item; fork spec on an engine without forks. Correct.
- `PrepareEach`, `prepareOne`: role with no skill list, `Prepare` error, no record. Correct.
- `Compare`: set without the compared engine → nil engine meets nothing, no panic. Correct.
- `Report`/`report`, `LookupSeat`: builder failure, unknown seat → temporary directory removed on each path. Correct.
- `seatsOf`, `seatSpecs`: model, effort and version cleared; the table clone leaves the original alone. Correct.
- `seattables.go` builders: no fan in `lenses.yaml` → **finding 3**.
- `currentWorktreeReport`, `manifestCmd`: registry error, empty slug, missing items, unmet only. Correct.
- `RenderDriverPrompt` move, `battenwatch.go`: behaviour unchanged. Correct.

**Findings**

1. **LOW, design**, `cmd/lym/main.go` (passage-reader closure)
   - `FileEntries` takes the Bolt lock and reads the store a second time. If that read fails (lock wait runs out, store changed or unreadable), the closure returns the zero `Standing` and throws away the passages already read.
   - The session then launches without its standing passages, although only the manifest's file-entry data failed. Before the diff, one successful read delivered them.
   - The two reads can also see different store versions.
   - Evidence: `cmd/lym/main.go:182-199`; `internal/heddleengine/render.go` `readPassages`/`read`; `internal/shuttleengine/passages.go` `StandingPassages`.

2. **LOW, design**, `internal/shuttleengine/claudeengine/manifest.go` (`manifestInputsFor`, `FindRoot` branch)
   - Every `FindRoot` error is treated as "no repository". The comment says `FindRoot` fails only in that case, but it also returns a raw `Read` error for an unreadable or malformed `.git` file (`internal/dotgit/dotgit.go:90-94`).
   - On that error the global and above-root instruction sources are silently left out, and CLAUDE.md files are keyed relative to the anchor. Nothing is logged.
   - Card 3 limits the no-root fallback to `dotgit.ErrNotRepository`.

3. **LOW, design**, `internal/shuttleparity/seattables.go` (`buildBurlerTables`)
   - A hub whose `lenses.yaml` defines no fan returns an error before the solo tables are built.
   - `lym shuttle manifest` then cannot name any burler seat, including the solo seats that need no fan.
   - Evidence: `seattables.go`, the `len(fans) == 0` return ahead of `engine.SeatTables(profile("solo"), opts)`. I did not check whether config loading already refuses an empty fan set.

**Tool calls** (5 of 6)

1. `pluginhook.go`, `creelFlagDirForHook`, `buildLaunchCmd`: needed the code before the runner call and the launch-line shape; none of it was read in full.
2. Role prefixes across the table builders: needed to check seat-name collisions.
3. Burler role naming and role constants: the second hop of call 2.
4. `dotgit.FindRoot`: its error set was not in context.
5. No fifth read beyond these four; the count is 4 of 6.
