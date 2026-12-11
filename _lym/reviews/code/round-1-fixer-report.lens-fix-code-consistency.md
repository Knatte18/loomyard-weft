```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens on the F1 to F5 change set. I reran the set searches for the two findings whose premise is a set, F1 (callers of `DeclaredPlaceholders`) and F3 (users of the revival rewrite).

Findings with a set premise:
- **F1**: complete. The only `DeclaredPlaceholders` hit left in the tree is the test row name `SetsTheDeclaredPlaceholdersAlone`, which is a string.
- **F3**: every member is covered.
  - The three `SetRevival(RevivalWrap(...))` call sites (`battencli/wire.go:1376`, `reedcli/cli.go:139`, `areacli/inside.go:273`) take the new type unchanged.
  - The test rewrites and the `reviveLine` and `reviveRecordingTented` callers all carry the new return.
  - The relaunch path in `hold.go` takes its mark from `RelaunchSpec`, not from the revival rewrite, so it needs no change.
- **F2**, **F4**, **F5**: no set premise to rerun.

**LOW** — `internal/reedcli/resume.go:38-46`: the resume verb still treats any non-nil error as total failure.
- A refused strand now makes `Resume` return the joined `ErrPaneScopeRequired` error beside a partly successful result.
- The verb prints only the error and skips `ensureWatchdogSpawned` and the envelope, although the other strands were relaunched.
- The `Resume` doc comment and `reedengine/doc.go` describe the partial result, but this caller and its `Long` help do not.
- `battencli/wire.go:1397` returns the error too, so it fails loudly there, which is acceptable.
- The review's `fix` asked to read the callers before choosing between a joined error and a Warn alone, so a reader would notice this gap. It is not wrong code.

No throwaway repositories were created.

Tool calls (1 of 6):
1. One combined grep for `DeclaredPlaceholders`, the revival rewrite symbols and the "stored mark" doc phrases, to rerun the F1 and F3 searches. My context held only partial greps that excluded some file types and the other callers.
