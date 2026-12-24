```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings and the sets each finding covers.

Sets left unchecked: none.

1. **LOW**: the F3 change to `IsForkSpawn` (`claudeengine/forktarget.go`) left two descriptions of the same behaviour as they were.
   - `ForkSpawnReader.IsForkSpawn` in `internal/shuttleengine/forktarget.go` still says it "reports whether the hook input payload describes a call that spawns a fork".
   - The `hook-fork-target` `Long` text in `internal/shuttlecli/hookforktarget.go` says "When the call spawns a fork, it records in the run directory…", and "Any other call records nothing."
   - A subagent's or a fork's own fork spawn now returns false and records nothing, so both should say that only the session's own fork counts.

2. **LOW**: `auditClusterRound` (`internal/burlerengine/cluster.go`) now returns warnings beside a violation, but its docstring still reads only "the first violation is returned as a hard error".
   - Its sibling `auditFixRound` was updated to say "It returns the warnings, beside a violation too".

Tool calls:
- `git grep` for the fork, push and throwaway phrases: my context did not show the stencils or the other docs.
- `git grep` for the `.scratch` literal, the half-runner call sites, and `gitmark` and `ForkTargetDir` users: the whole-tree set was not in context after the edits.
- `sed` of the `shuttleengine/doc.go` section, with the stencil and docs grep: that doc was not in context.
- Narrowed grep of the stencils, `docs/overview.md` and the "by name" wording: the previous output was too large to show.
- `sed` of `shuttlecli/hookforktarget.go`: that file was not in context.

I created no throwaway repositories.
