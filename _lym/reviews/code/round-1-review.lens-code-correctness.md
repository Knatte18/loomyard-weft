```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches, the case run, and the result**
- `File.PlacementMode` (`internal/areaengine/file.go:75-77`):
  - With `WindowPlacement` set to `""`, it returns `same` through `cmp.Or`. Correct.
  - With `off` or `next`, it returns the value unchanged. Correct.
- `File.validate`, placement branch (`file.go:119-121`):
  - An absent key or `window_placement: ""` is skipped, and the file then reads as `same`. Correct.
  - An explicit `null` decodes to `""`. Correct.
  - Unquoted `off` decodes as the string `"off"`, since yaml.v3 does not read `off` as a bool into a string field, and it passes. Correct.
  - `sideways` and `OFF` are refused with `key "window_placement" holds "sideways"; must be one of [off same next]`. `LoadFile` wraps that with the file's path and the way forward. Correct.
  - The placement check runs before the path checks, so the first error reported changes for a file with several faults. That is harmless. Correct.
- `LoadFile` and `WriteFile` round trip with `next`: the key has `omitempty`, so an unset field writes nothing. An existing area file without the key loads unchanged and is rewritten without the key. Correct.
- `supervise` (`internal/areacli/inside.go:153`): the mode is taken from the `file` that was already loaded and validated, so it is never empty. A failed load returns before this line. Correct.
- `wireHostExits` / `openHostWindow` (`hostexits.go:41-67`):
  - The closure captures `placement` by value, and `--placement <mode>` is appended after `--title`. Correct.
  - When Konsole is missing, it returns before the placement child starts, as before. Correct.
  - When the placement child fails to start, the failure is logged and nil is returned. Correct.
- `placeWindowCmd`: `--placement` is required. An explicit `--placement ""` gets past cobra's required check, and `Mode ""` then places as `same`, since only `off` and `next` are special-cased. The supervisor never passes an empty value, and the verb is internal. Correct.
- `placeHostWindow`:
  - When `kwinplace.NewRunner` fails, the window is recorded unplaced and the failure is logged. Correct.
  - The build error of the old request is gone, along with its failure path. Correct.
- `hostPlacementRequest` with mode `same`, `Prime: true`, and `PrimeWorktree` equal to the worktree:
  - `needsAnchor` is false for a prime window, so the anchor is the current desktop. `Plan` starts at the remembered home or else at the current desktop, and `next` is not stepped for a prime window (`planner.go:198`). This matches the docs. Correct.
  - With `off`, the window is logged at `placeLocked` and recorded unmoved. Correct.
  - `ModeOf` now returns the area mode for every worktree. It reaches only `homeIsCounted` and `StandInAnchor`, which a prime window never takes. `Place` runs no retile or seating, and its `afterPlace` is a no-op. So no other remembered window moves. Correct.
- Version skew across a deploy, or a rollback, while a supervisor is running: **not correct**. See finding 1.

**Findings**

1. Severity: LOW. Class: design.
   - **Location:** `internal/areacli/placewindow.go:76-78` and `internal/areacli/hostexits.go:64-66`.
   - **Summary:** a supervisor started on one lym build launches `place-window` from whatever binary now sits at its `os.Executable` path. The `--placement` flag is new and required, so the window opens but is neither placed nor recorded when the two builds differ:
     - A supervisor started before this change runs the new binary after a deploy without passing `--placement`. Cobra refuses with "required flag(s) "placement" not set".
     - After a rollback, a new supervisor passes `--placement` to the old binary, which refuses the unknown flag.
   - **Effect:** in both cases cobra exits before `placeHostWindow` runs. Unlike every other failure path of the verb, `recordUnplacedHostWindow` never runs, so the window has no remembered place until the area is restarted.
   - **Evidence:**
     - `placewindow.go:76-78`: `MarkFlagRequired` covers `placementFlag`.
     - `selfexec/binary.go:48-50`: `LymBinary` is `os.Executable`.
     - `deploy.go`: nothing there restarts the supervisor.
   - **Fix:** default `--placement` to `same` instead of making it required, so an older supervisor's call still places and records. Alternatively, state in the docs that the area restarts after a deploy.

Tool calls:
1. `internal/kwinplace/seat.go` and the seat and retile hits in `flow.go`: to check whether `ModeOf` or the new mode reaches the moves of other windows, since the manifest held only the `req.Mode` grep lines.
2. `flow.go` `Place` (lines 184-215 and 455-500) and `retile.go` `leftReason`: to confirm `Place` runs no retile or seating and to see how `Worktrees` is used.
3. `selfexec.LymBinary` and a grep of `deploy.go` for a restart: to check whether a running supervisor can spawn a child from a different build.

I created no throwaway repositories.
