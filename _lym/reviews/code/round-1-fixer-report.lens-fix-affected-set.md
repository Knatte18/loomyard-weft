```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches of the set-premised findings against the fix.

**Left unchecked by a search of their own:** F3, F4, F7, F18 and F19. From context alone, both ssh waits in `farmssh.go` now log their teardown (F7).

**Findings**

- **LOW**: changed text `stop()` in `startScriptRun`, `internal/gatecli/pair.go` (F16).
  - **Summary:** the fix removed the window prompt from the start script, but its twin in the farm server is left.
  - **Evidence:** `cmd/lymfarm/main.go:338-355` still has `holdWindow`, documented as "waits for a key on the controlling terminal, so a window opened for this program stays readable", and it prints "Press a key to close this window." It is called at `main.go:155` and `:158`. A start under `setsid` has no controlling terminal, so it returns at once there. `git diff main...HEAD --stat` in the parent's context lists no change to `cmd/lymfarm`. I did not read the code around the two call sites.

No findings for the other sets searched:
- **F2:** the only test that starts a start script outside `rig.start` now uses `lymbin.StartFarm`. `runInstallProgram` runs only the install program.
- **F6:** every test that runs `farm pair` past the pre-ssh refusals gets its environment from `sshHome` or `sshPairing`.
- **F14:** the two no-RAM-root sites are changed, and `runningError` already says to stop the server first.
- **F15:** the search found no remaining "pasted command" wording in the farm packages or the farm docs.
- **F21:** the farm site uses `proc.Reap`. Other hand-rolled reaps remain at `internal/loomcli/drivewiring.go:495`, `internal/orchcli/spawn.go:46` and `internal/gatecli/detachfront.go:182`. They lie outside the change, though they contradict the review's "every other detached spawn" wording.

No throwaway repository was created.

**Tool calls**
1. Searched test files for start-script and install-program uses (F2); my context did not show all test files.
2. Searched test files for paths that reach pair, start or ssh (F6); the other farm test files were only partly shown.
3. Searched non-test Go and docs for farm-start way forwards (F14); my context covered only some packages.
4. Searched the farm packages and docs for paste, window and tty wording (F15, F16); no such search was in context.
5. Read `cmd/lymfarm/main.go` lines 300-365 and its `holdWindow` references; the file was not in context.
6. Searched for hand-rolled `Wait` goroutines (F21); no such search was in context.
