```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F2 fix agrees with its surroundings and covers every member of each finding's set.

**Sets left unchecked:** none.
- F1: the preamble outcome and the index entry now agree.
- F2: I searched the tree for the figures, `session_bytes` and the slug, and read the change description.

**Findings:**

1. **MEDIUM**: the change description `_lym/landing/summary.md` still carries the claims F2 removed, so it now contradicts the page.
   - It says "a restore opens 16 tunnels to `api.nuget.org` at once, and each sends about 1.9 KB, so it sends about 31 KB before its first package request".
   - It says `docs/tenter-network.md` gains a bullet "saying that a `session_bytes` below them cuts every restore". The bullet no longer says that.
   - It gives the Claude Code figure as "in the log's 52 sessions", while the parent's own count over the whole log was 96 sessions with max 4178.
   - The fix rubric's sibling rule covers this. The fixer may edit this file, and must then run `lym loom validate-description`.

2. **MEDIUM**: `docs/tenter-network.md`, the new bullet "The same log shows a tented Claude Code session sending about 2 KB to untrusted hosts, and at most about 4.2 KB."
   - "That log" is defined just above as the events "on 2026-12-18 and 2026-12-19".
   - The parent's jq over those two days gave max 2004 bytes. The 4178 maximum comes only from the whole log, which starts 2026-12-13.
   - The 4.2 KB figure is therefore attributed to dates that do not hold it.

3. **LOW**: `docs/tenter-network.md`, "the `session_bytes` budget of 16384 then in force cut it first".
   - "Then in force" implies the budget has since changed.
   - The shipped policy still sets `session_bytes: 16384` (`internal/tenting/agentpolicy/grants.yaml:480`).

Tool calls:
- `grep` of the tree for the figures, `session_bytes` and the slug: my context held no tree-wide search.
- `cat _lym/landing/summary.md`: my context had not read the change description.
