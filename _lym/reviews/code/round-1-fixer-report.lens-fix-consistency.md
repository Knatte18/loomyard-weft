```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round's change set against its surroundings.

1. **MEDIUM**: `carriedCapKillLine` (`internal/gatecli/tierrun.go`), the new message text.
   - It spells `reed.pane_memory_max_mib` as a literal inside the format string.
   - `PATTERN.md:17` (`PATTERN-config-key-names`) requires a key named in a message to be rendered in Go by `configengine`'s key-name helper from named constants.
   - The same function's other key goes through `tierKeyName(..., tierMemoryMBLeaf)`.

2. **MEDIUM**: `_lym/landing/summary.md`, "What changes", the bullet the fixer left as it was.
   - It still says "A shell with no `memory_mb` whose scope fails to start is a refusal … The build's shell gets the same refusal".
   - The fixer's rewritten bullet above it, `runScopedPlatform` and `internal/gatecli/doc.go` now say that with no cap to keep, a shell whose scope cannot start runs in place. The refusal holds only under a carried cap, or when the check passes and the real scope still fails.
   - The "Design decisions" line "Without the check those runs would turn into refusals" has the same stale twin: it is true only under a carried cap.

3. **LOW**: `internal/gatecli/tierrun_memorycap_linux_test.go`, the new doc comment on `runTierShell`.
   - It reads "a tier with no memory_mb", a bare config key name in a comment.
   - This is the defect F1 fixed in `doc.go`; `PATTERN-config-key-names` requires `gate.tiers.<tier>.memory_mb`.

4. **LOW**: `internal/gatecli/build.go`, the `runBuild` doc comment.
   - `runBuild` now logs a carried-cap kill and writes its line to stderr and the build log.
   - The doc comment still lists only the run record and the summary line as what it writes, and says nothing of the kill leaving the exit code to decide. `runTiedChild`'s and `runInvocations`' comments were updated for the same change.

Tool calls:
- One `grep` for twins of the changed statements (cap line, `RunScopedVia`, scope wording in templates and docs) and for the `PATTERN-config-key-names` text. My context lacked the pattern's wording and the files the fixer never opened.
