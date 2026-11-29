```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set-premised findings' searches and check that the fix covers every member.

Unchecked findings: none. I checked F2, F3, F7 and F8 (rows and branches), F4 and F5 (sites describing the line and notice) and F6 (notice lists). F1 has no set premise.

**Findings**

- **LOW**. Changed behaviour: warn again after a far-moved deadline (F5). `internal/darnengine/template.yaml:3` was left as it was.
  - The `writer_timeout_notice_min` comment still says "the run's parent gets one notice" and says nothing about a second warning.
  - Its twins now carry the rule: `internal/darnengine/doc.go` (added sentence after line 27), `internal/shuttleengine/doc.go` (added after line 81), `docs/overview.md:689-691` and the change description.
  - The comment is the text a user reads when tuning the key.

Everything else is covered:
- **Tests (F2, F3, F7, F8):** the table now has rows for the busy-session retry and its spacing, the pause deferral, the empty `LimitKey` and the failing notifier. `wantRaise` is true on every other row that gets a notice.
- **F6:** `docs/overview.md` is the one list outside `shuttleengine/doc.go` that enumerates these parent notices, and both now name the deadline notice.
- **F4:** no remaining doc or config comment says the typed line names a duration.

**Tool calls**
- `git grep` for edit-loop, notice and key names with `':!_lym'`: to find sibling sites my context lacked. It failed on the pathspec.
- `git grep` for the deadline-line terms with the same pathspec: same reason, and it failed the same way.
- `git grep` over docs, `doc.go` and YAML for edit-loop, deadline-notice and one-notice wording: to find notice lists and "one notice" claims in files I had not seen.
- `git grep` for "Shuttle notice" and the notice-list phrasing: to find any other enumeration of the parent notices.
