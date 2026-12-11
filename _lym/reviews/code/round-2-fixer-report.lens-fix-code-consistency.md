```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F11 change set.

Findings whose set I left unchecked: none.

1. `LOW`: `internal/shuttleengine/tentcredentials.go`, field doc of `tentCredentials.oldPlace` (not edited, but the change reaches it).
   - Summary: the doc is now false inside a closed area.
   - Evidence: it says "oldPlace holds each token file an older lym left in lym's per-user config directory." The new branch in `OldPlaceTokenFiles` fills it there with the `credentials.json` and `slack.json` paths "whether or not they exist".

2. `LOW`: `_lym/landing/summary.md`, "Design decisions", first bullet (not edited).
   - Summary: its example of a failed move is stale beside the new Migration sentence.
   - Evidence: it says "Areas and Slack keep working while a file cannot be moved, for example under an area's confinement." The added line says a config directory the process may not list, "as inside a closed area, has nothing it can move and is no error". Under the default grants, an area therefore produces no failed move. One could still arise only where a hub grant makes the directory readable.

The other siblings I checked agree with the change:
- The callers of `CredentialDir` still hold.
- `installAreaSeams` installs the area token from the root pre-run, so the in-area revival at `internal/areacli/inside.go:273` gets the by-name fallback.
- The comment on `lymCredentialDir`, `githubclient/doc.go` and `docs/area-contract.md` do not contradict it.

Tool calls:
- `cmd/lym/main.go` pre-run and a `RevivalWrap` grep: my context lacked where `installAreaSeams` is called and which callers revive.
- Grep for old-place and `ErrCredentialMigration` references: my context lacked sibling mentions outside the two changed source files.
- `internal/areacli/hub.go` comment and a `docs/area-contract.md` grep: my context lacked both texts.

I created no throwaway repositories.
