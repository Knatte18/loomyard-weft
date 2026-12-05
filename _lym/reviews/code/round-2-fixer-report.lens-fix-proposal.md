```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F10 proposal, the section 5 rows and section 1 entries, against the launch-flags digest.

No findings that change a row's claim. I checked each against `session-launch-flags-digest.tsv` and the other session digests.

- **Rows (a), (c) and (d):** the digest matches.
  - `.config.json` and `state/hybrid-settings.json` are `stat ENOENT` at start.
  - `mcp-needs-auth-cache.json` and `policy-limits.json.stamp.json` are `read ENOENT` at start. "Looked up, not read" holds, since both are absent.
  - `<account>/ide` is `list` and `stat ENOENT`, 12 calls each, at start and turn.
  - `<account>/dev-mods/<session>` is `list ENOENT` at start.
- **Row (b):** `mcp-discover` appears in the digests of sessions 1 to 5 only, once each, and is absent from the launch-flags digest. "Looked up by sessions 1 to 5, not by session 6" is exact.
- **Section 1 absent entries:** `ide/` and `dev-mods/<session>` appear as absent in the first table's config-directory row. That agrees with the digest, which shows no existing `<account>/ide`. The existing `~/.claude/ide` row stays distinct, so nothing contradicts it.

One formatting finding:

- **LOW:** the extended leaves-open bullet breaks the 120-character line rule from `prose`. The second line, "`mcp-needs-auth-cache.json` and `policy-limits.json.stamp.json` in the config directory were looked up under the flags and not planted.", is about 135 characters of text. Break it at "were looked up under the flags".
  - This is not a finding under the rubric's three severities for content, so treat it as a style nit if you act on it.

Tool calls: one `grep` on the session digests in `account-dir-trials/data/`, which the context lacked and which was needed to check the F10 rows against the data.

Throwaway repositories created: none.
