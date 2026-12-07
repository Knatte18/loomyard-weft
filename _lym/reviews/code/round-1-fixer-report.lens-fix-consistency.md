```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set.

1. **LOW**: `internal/lymdirs/dirs.go:305`, the `FarmMachineRecordName` comment.
   It was left stale: it still says the file "records each paired hub's packages".
   The record now also holds each hub's public key (`farmMachine.Keys`), as the `farmmachine.go` header and `farmdoc.go` say.

2. **LOW**: `docs/overview.md:1174`.
   This twin of the changed `docs/gate-farm.md` bullet was not updated.
   It still says the setup script "authorizes the hub machine's key for the farm user alone".
   `gate-farm.md` and `farmdoc.go` now say every recorded public key is authorized.

3. **LOW**: `internal/gatecli/farmssh.go:238`, the `rem 5.` line inside `farmSetupScript`.
   It still says "taking the hub machine's key for {user} alone".
   Step 5 now authorizes each of several keys through `{authorize}`, and the Go comment above was changed to "keys".

4. **LOW**: the changed bullet in `docs/gate-farm.md:59` ("authorizes each public key the paired hubs' `ssh` offers there ...").
   The rewritten line is well over the 120-character limit of the prose rules. Its siblings in that list wrap at clause boundaries.

No throwaway repository was created.

Tool calls:
- One Bash call (grep over `internal`, `docs` and `pattern`, plus spans of `docs/gate-farm.md`, `docs/overview.md` and `PATTERN-gate-farm`): my context lacked the other mentions of the key and record, the overview paragraph and the pattern text.
