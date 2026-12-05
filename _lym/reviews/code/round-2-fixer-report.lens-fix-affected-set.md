```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F10's fix covers every config-directory path the launch-flags digest shows looked up.

**MEDIUM — F10 row set (section 5 rows and the leaves-open item), not every looked-up path is covered.**
Section 5 and the leaves-open list still have no row for these paths, all in `<account>` in `session-launch-flags-digest.tsv` and all looked up by session 6 under the flags. The review did not name them, but they are the same kind as F10's paths.
- `state/repeat-command-never.json`, `state/repeat-command-mark.json` and `state/repeat-command-days.json` (read, ENOENT)
- `state/deleted-transcripts/<hex>` (stat, ENOENT)
- `plans` (list, ENOENT)
- `jobs` (list, ENOENT) and `jobs/<hex>/{state.json,order,group,stateOrder}` (stat, ENOENT)
- `debug` (list, ENOENT)
- `feedback/drafts` (list, ENOENT)
- `telemetry` (list, ENOENT)
- `.last-update-result.json` (read, ENOENT)
- `cache/my-closed-issues.json` and `cache/model-catalog/masked-ids.json` (read, ENOENT)
- `sessions/.fleetview-heartbeat` (stat, ENOENT)
- `projects/<slug>.<hex>/connector-downloads` (stat, ENOENT)
- under `plugins/`, `flagged-plugins.json`, `installed_plugins_v2.json`, `plugin-directory-marketplace.json` and `known_marketplaces_claudeai.json` (read or stat, ENOENT), and `plugin-directory-cache-v2.json` (stat, ok)

A catch-all row (or a phrase in the leaves-open item) saying that session 6 also looked up other absent state, cache and job paths in the config directory, none planted and none tried, would close it. The `plugins/` entries could go into the existing `plugins/` row.

**Covered, no finding.**
- Every path the fix added is in the digest with the stated result.
- `state/hybrid-settings.json`, `.config.json`, `mcp-needs-auth-cache.json` and `policy-limits.json.stamp.json`: ENOENT, start.
- `ide`: stat and list, ENOENT, start and turn.
- `dev-mods/<session>`: list, ENOENT, start.
- The digest has no `state/mcp-discover-verdicts.json` row, which matches the "not by session 6" claim.
- `agents/`, `commands/` and `skills/` were planted and looked up. Their section 5 row says "no, session 6", consistent with section 4.
- No `rules`, `output-styles`, `workflows`, `routines` or `themes` hits except `themes`, which row 311 already covers.

**Calls made (2):**
1. Listed the unique `<account>/` lookups of the launch-flags digest, with `head` for the header. My context lacked the digest.
2. Grepped the digest for `.config.json`, dotfiles and the unplanted directories, because the first call's output was cut at 120 lines.

No throwaway repositories created.
