```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's code, which is `contracts/orchrole/orchrole.go` and `count_sections.py`.

**Cases run**

- **`orchrole.go`, the new `//go:embed` vars (`benches`, `operatorTools`, `pullRequest`, `raddleSplit`, `stopForks`):** each embedded file exists in `contracts/orchrole` (listing in the manifest). Each opens with a `&lt;!--` comment, then a `# ` heading, and holds no `{{`. Correct.
- **`orchrole.go`, the `OnDemand` map:** each new key equals its file name, so `RenderRoleFile` writes it under the name the role cites. The role lists each new file once, as a `` - `name`: `` line (`orch-role.md:39-50`). That satisfies `prompt_test.go:193` and `:301-313`. Some events wrap to a second line, as `role-benches.md`'s does; `role-run-calls.md`'s entry already ran over three lines before the change, so `HubRole`'s event parse already handles that. Correct.
- **`count_sections.py`, `count_file`, cut-off filter:** an entry with no `timestamp` gives `"" &lt; CUTOFF` and is skipped. An ISO timestamp `2026-12-03T00:00:00.000Z` compares as a string at or above `2026-12-03T00:00` and is kept. Correct.
- **`count_file`, a malformed JSON line:** it is skipped through `JSONDecodeError`. Correct.
- **`texts_of_assistant`, message `content` as a plain string rather than a list:** iterating the string yields characters, and the `isinstance(part, dict)` guard skips each one. That assistant text then goes uncounted, but orch transcripts carry list content. Correct for the input.
- **`texts_of_assistant`, a tool call with no input:** `inp.get` falls back to `""` and `{}`. Correct.
- **Matching an `Agent` call with `^AGENT:`:** the `re.M` flag anchors at the prefix. Correct.
- **Trigger dedup:** a mail id seen twice in one file is counted once. The set is per file, so one id across two sessions counts twice, but creel mail reaches one orch. Correct.
- **`MAIL` regex:** `.` stops at a newline, so the body is the mail's first line, and every trigger anchors at the body start. Correct.
- **`main`, `sessions_with`:** the `ACTIONS` and `TRIGGERS` keys never collide. Correct.
- **`main`, zero files:** it prints `sessions: 0` and zero counts. Correct.
- **The "landing line" trigger `(?i)landed|landing`:** this one is wrong; see finding 1.
- **The "board: parked" and "board: lane" actions, `"parked"` and `"lane"`:** they match any assistant command or text holding the quoted key, reads included, yet the report labels them "writes". This is a proxy the report acknowledges ("A signature counts a call, not a decision"). No finding.

**Findings**

1. **LOW, class `design`, `docs/research/tokens/orch-role-section-use-2026-12-10/count_sections.py:79`.** The "landing line" trigger `(?i)landed|landing` matches any mail whose first line mentions landing. That includes `[dobby notice]` landings into a beam and `[run watch]` or `[batten notice]` lines naming Land or landing failures. Its count of 238 therefore overlaps the notice rows rather than counting landing notices, yet `report.md:250` presents it as "After landing | landing lines | 238". Evidence: `count_sections.py:79`, the trigger loop at `count_sections.py:143-145` (no `break`, so one mail counts under several keys), and `report.md:250`. Fix: anchor the signature at the landing notice's own opening, or relabel the row in the report as mail mentioning a landing.

No tool calls made; no throwaway repositories created.
