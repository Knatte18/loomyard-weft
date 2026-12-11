```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F11 proposals the fix carried out (fix-proposal lens).

**LOW**: `migrateCredentials` in `internal/githubclient/credentialdir.go`: the new `if errors.Is(err, fs.ErrPermission) { return nil }`, its doc line ("has nothing it can move and is no error"), and the matching sentence in `_lym/landing/summary.md`.

- **Summary:** the review's premise, that a process which cannot list the old place can move nothing from it, holds in a closed area but not everywhere. The skip applies everywhere, so a failed move outside an area is now silent.
- **Case:** outside an area, the config directory has mode 0o300 (write and search, no read) and holds `slack.json` or `credentials.json`, which an older lym can still write by name.
  - The process could move each file by its fixed name with `rename`, so "nothing it can move" is false.
  - `CredentialDir` returns `(dir, nil)`, so `hubgeom.SlackMachine` and the other callers log nothing. Slack then looks for its token in the new directory and does not find it, with no warning naming the cause.
  - Before the fix, this returned `ErrCredentialMigration` with "open …: permission denied".
- **What still holds:** a tent start outside an area is still refused, because `OldPlaceTokenFiles` returns the listing error there. No token becomes readable by a tent, and this needs an unusual hand-set mode.

I built no other case against the proposals. The fixed-name return is limited to a process with an area token installed. `installAreaSeams` runs from the root `PersistentPreRunE`, so the in-area revival wiring in `internal/areacli/inside.go` has that token. A fixed name that does not exist is skipped by the probe script.

Tool calls:
- `sed` of `cmd/lym/main.go` lines 335-372 and a grep for `RevivalWrap`: my context did not show where `installAreaSeams` is called or which processes run the revival check.
