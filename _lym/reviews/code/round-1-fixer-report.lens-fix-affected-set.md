```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for the set-premise findings (F2's constant declarations, F1's callers of the known config directories).

**F2 (account key and the `default`/`auto` values declared once).** No findings. A search of Go and markdown files finds no `AccountSettingKey`, `defaultAccountName`, `autoAccountName` or `boardengine.AccountDefault`/`AccountAuto` left. The only declarations of `"account"`, `"default"` and `"auto"` for this purpose are now in `internal/beamsetting/beamsetting.go:34-41`. The other hits are unrelated: `numberedAccountLabelPrefix`, `configengine.LayerDefault`, `sandboxAuto`, `RaddleModeAuto`, `defaultEffortKey` and `defaultSourceText`.

**F1 (callers of the known config directories).** No findings. Every reader goes through `knownConfigDirs`, which calls `addAccountConfigDirs`:
- `transcriptread.go:138` (`sessionProjectDir`).
- `transcriptread.go:206` (`LocateSessions`).
- `resume.go:42`, `resume.go:74` and `resume.go:158`.

So the retired-list directories reach the transcript carry, the resume check and the live readers.

**Not checked:** F3, F5, F6, F7, F9 and F10 premises are single sites, not sets.

Tool calls:
1. `grep` for the old identifiers and `"default"`/`"auto"`/`"account"` constant literals, to check F2's set.
2. `grep` for `knownConfigDirs`/`addAccountConfigDirs` callers, to check F1's set; `resume.go` was not in my context.
