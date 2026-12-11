```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** The record has no plan and its `Added after Discussion` section is empty, so the board entry's `## Goal` gives two goal points:

- **G1:** the worktree layer refuses `CategoryExecutable` and `CategorySourcedFile` keys, on load and in `lym config --layer worktree --set`. This covers `reed.tmux`, `reed.shell`, `reed.tmux_conf` and `reed.buttons`.
- **G2:** `shuttle.tenting` is settable only in the hub's default layer and the template. A worktree, machine or local layer that sets it is refused.

**Per change:**

- **C1:** `ValidateWorktree` and `closedToWorktree`, plus the check in `readLayers` when `dirs.Board != ""` (`internal/configengine/layers.go:432-456`, `:633-638`). Traces to G1 on load, and to G2 for the worktree layer.
- **C2:** `validateOverride` gains the worktree case and the `base` argument, passed from `setEntries` and `setSparse` (`internal/configengine/set.go:182`, `:194-206`, `:255`). Traces to G1's `--set`, and to G2's refusal on a worktree write.
- **C3:** `Edit` drops its early return, so a hub worktree editor save runs `ValidateWorktree` and is restored when refused (`internal/configengine/edit.go:187-207`). This is forced by G1: without it the same file takes the closed key through the other write verb of `lym config`, and the next load refuses it.
- **C4:** the new `CategoryConfinement`, with `shuttle.tenting` moved from `CategoryNone` to it (`layers.go:150-152`, `internal/shuttleengine/config.go:153`). Traces to G2.
  - The local layer refuses it as a non-None key.
  - The machine layer refuses it in `ValidateMachine`, as non-Machine. Shuttle has no machine key anyway, so `selectedLayer` refuses `--layer machine` for it.
  - The worktree layer refuses it through C1 and C2.
- **C5:** the local refusal of a confinement key names the default-layer set as its way forward (`layers.go:409-413`, `defaultLayerWayForward`). Forced by C4, since a refusal must name a way forward.
- **C6:** docs and comments, all forced by C1–C4, which make the old text stale:
  - `configengine/doc.go`, `configcli/doc.go`, `Edit`'s and `Set`'s doc comments, `set.go`'s file header and the `Category` type comment;
  - `pattern/PATTERN-config-layers.md`;
  - the `docs/overview.md` tenting paragraph, the `shuttleengine/template.yaml` tenting comment, the `Config.Tenting` comment and the `gateConfinement` comment;
  - the study's preamble and README index entry, which `PATTERN-research-preamble` requires.
- **C7:** new test rows in `TestLoad_LayerStack`, `TestValidateLocal`, `TestSet` and `TestEdit`, and the new `TestLoadConfig_TentingOnlyFromTheHubDefault`. Forced by C1–C5.
- **C8:** `TestRunner_TentingChanged` now flips the switch in the default layer (`internal/shuttleengine/tentingrestart_test.go:19-60`). Forced by C4, since a local file can no longer hold the key.

**Per decision:**

- **G1** is built by C1 (load) and C2 (`--set`), with C3 forced. It covers the reed keys through their classification: `tmux`, `shell` and `buttons` are Executable and `tmux_conf` is SourcedFile (`internal/reedengine/config.go:67-80`).
- **G2** is built by C4, which closes the local and machine layers, together with C1 and C2, which close the worktree layer. The template keeps the key (`template.yaml:533`), and `setHubWide` writes the default layer through `validateOverride`'s base path, which checks nothing.

**Findings:** none.

- Every hunk traces to G1 or G2, or is forced by a change that does. No `Pattern-Departure:` trailer is needed.
- Neither goal point is left unbuilt.
- A standalone worktree's file is the base and takes no check. I read G2's "hub's default layer in Bolt" and G1's motive, a file that lands with its task, as hub-scoped, so I raise no scope finding for it.

**Tool calls:** none. My inherited context held everything the procedure needed. I created no throwaway repository.
