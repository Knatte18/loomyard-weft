```yaml
lens: fix-affected-set
outcome: reported
```

**Findings** (fix-affected-set lens). Only F3 has a set premise, and only the `Disarm` callers were a set to cover. F1 and F2 changed `awaitParentBeforeLaunch`, which has one caller, `ArmDesktop` at `arm.go:59`, and that caller still holds.

1. **LOW**: `internal/kwinplace/prelaunch.go:106-113` (`disarmUnlaunched`), a `Disarm` caller the fix did not cover.
   - **Summary:** `Runner.Disarm` now returns `ErrScriptMissedWindow` for any script still loaded after the grace read.
   - **Evidence:**
     - `disarmUnlaunched` runs only when `launcher.Open` failed (`prelaunch.go:98-100`). No window was launched, so the armed script is always still loaded.
     - It therefore always gets `ErrScriptMissedWindow`, even though the unload succeeded, and logs `"the script armed for a window that did not launch was not unloaded"` with that error. The line is wrong, and the unload itself worked.
     - `Disarm` also now adds a `unloadPoll` sleep to every call (`runner.go:225`, `stillLoadedAfterGrace`).
   - **Fix direction:** `disarmUnlaunched` should ignore `ErrScriptMissedWindow`, for example by checking `errors.Is` before logging. The other callers hold: `Flow.disarm` (`flow.go:266-273`) handles the sentinel, and `NewFlow` (`flow.go:117`) only passes the method along.

I left nothing unchecked.

**Calls made:**
- `grep` for `Disarm`, `ErrScriptMissedWindow`, `awaitParentBeforeLaunch`, `awaitParent(` and `ArmDesktop(` across the non-test Go files, to list every caller. My context did not hold callers outside `kwinplace`.
- `Read` of `prelaunch.go:85-130`, to see how `disarmUnlaunched` uses the `Disarm` result. That file was not in my context.

I created no throwaway repositories.
