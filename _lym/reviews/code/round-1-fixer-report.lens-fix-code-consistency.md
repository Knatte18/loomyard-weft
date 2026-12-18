```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings and the sets it had to cover.

**Findings whose set I left unchecked:** none. F4's "no systemd" set and F5's writers of `State.Cgroup` were covered by searches already in context.

1. **LOW.** Changed text: the watcher's `Start` closure in `internal/orchcli/dobbywatch.go`, which now calls `beamUpWorktree`.
   - **Summary:** sibling text still says the check starts the dobby through `BeamUpWorktree`.
   - **Evidence:** `internal/orchcli/doc.go:88` reads "is brought up again through `BeamUpWorktree`". `_lym/landing/summary.md` reads "brought up through `orchcli.BeamUpWorktree`" and "**The start goes through `BeamUpWorktree`.**". The fixer reworded only the `primeDobbyWatch` doc, to "as BeamUpWorktree does".

2. **LOW.** Changed text: `beamUpWorktree`, added at the end of `internal/orchcli/dobbywatch.go`.
   - **Summary:** the shared body of the exported bring-up now sits in the watcher's dobby-check file.
   - **Evidence:** the file header is "dobbywatch.go wires the prime's orch watcher's check of the prime's dobby." `BeamUpWorktree` in `start.go` now delegates into that file, and `loomcli` and `battencli` call `BeamUpWorktree`. A reader of the header would not look there for it.

No other disagreement found:
- `DobbyWatch.Start` and `Hold` have one production constructor and one test, and both are updated.
- `pattern/PATTERN-daemon-wakeups.md:27-28` still holds.
- `pattern/PATTERN-dobby-runs.md:11` still holds, since `beamUpWorktree` goes through `BeamUp`.

Tool calls:
- One Bash grep of `pattern/PATTERN-daemon-wakeups.md`, `pattern/`, `docs/*.md` and `internal/*/doc.go` for the dobby check and `BeamUpWorktree`; my context had only single matching lines of these.
