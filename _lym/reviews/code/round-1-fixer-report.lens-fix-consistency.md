```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set.

1. **MEDIUM** — `_lym/landing/summary.md`, "**The Claude launch.**" bullet (lines 17-18), which the fix did not update.
   - It says: "Inside an area, a Claude launch exports `XDG_STATE_HOME` as the area directory's `claude-state`, beside `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR`."
   - F1 made this conditional: `accountenv.go` `accountLaunch` sets it only when `filepath.IsAbs(c.lymStateHome)`.
   - F2 stopped exporting it: it is now set on the Claude command alone, and `statement` leaves it out.
   - `docs/area-contract.md` and `claudeengine/doc.go` were updated to say both, so the description now contradicts them. An edit there needs `lym loom validate-description` afterwards.

2. **LOW** — `_lym/landing/summary.md`, "**Area start.**" bullet.
   - It says only that start creates each write grant's directory.
   - After F8, `mkdirPrivateBeneath` also sets that directory to 0700, including one that already exists. This is a behaviour change on every start that the description omits.

Tool calls (throwaway repositories: none):
- grep of `_lym/landing/summary.md`, the area doc files and the `OpenLaunch` comment for state-home wording: none of these were in context.
- `sed` of summary.md lines 14-30 and the `OpenLaunch` doc comment: the grep showed only matching lines. The comment needs no change.
