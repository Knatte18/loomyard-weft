```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set for F1–F5.

Sets left unchecked: F2 (the list of changed tests the tier run left out; I did not rerun that search).

Findings:

1. **LOW**, `internal/configengine/layers_test.go` (`confined` spec in `TestValidateLocal`): the fixer removed the confinement category and its line on this spec, but the variable is still named `confined`.
   It now only adds a sourced-file key (`confined.Categories["port"] = configengine.CategorySourcedFile`), and the rows that use it test executable and sourced-file refusals.

2. **LOW**, `internal/shuttleengine/claudeengine/resume_linux_test.go`: F5's header edit dropped "as a confined session is", but the rest of the file still speaks of confinement.
   It keeps `confined`, `confinedPID` and the skip message "which a confined session needs" (line 32), which is F5's stale premise in the same package.
   `internal/gatecli/counters_test.go` quotes that message only as fixture text, so it need not change with it.

3. **LOW**, `lymnet/farmlisten/doc.go`, section Gate calls: the added "So is a lease or repin request of a caller that cannot be read." sits after "a lease request of a process that has exited is refused".
   Read together, they suggest an exited caller's repin is served, but `answerRepin` calls `exitedPeerRefusal` and refuses it too.

F3 and F4 have no remaining members: my searches found no `ServerPanes.Bindings` mention and no `CategoryConfinement` or confinement-category text.

Outside this lens's scope: "confined session" wording remains in `reedengine`, `lymdirs`, `netdirs`, `standalonestate`, `fabricengine/remoteonly.go` and `PATTERN-lym-files`. F5 named only `proc` and `claudeengine`.

Tool calls:
- Repo-wide grep for confinement wording: my context only had it for `proc`, `shuttleengine`, `lymnet` and `pattern`.
- Grep for peer-refusal wording and `ServerPanes.Bindings`: my context had no search of the docs outside the files read.
- Grep for confinement-category references: my context's search predated the edits.
