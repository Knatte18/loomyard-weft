```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case and report where a step's input or end state misses.

**Findings**

1. **BLOCKING, D7 against D16: `refresh` makes stored anchors stale.**
   - D7 says a block's anchors stay valid "because the code does not change".
   - Case: the parent landed code in `a.go`, and `refresh` merges it cleanly. `a.go`'s pending `docstring_long` block still holds token indexes from before the merge, so the worker is pointed at the wrong comments and `settle` rejects its work.
   - D16 covers conflicted files only. Files the parent added, deleted or renamed get no area, and a settled file with new parent comments stays settled.
   - Fix: after `refresh`, divide again every file the parent changed, and reopen settled ones where the parent changed comments.

2. **MEDIUM, D11 and D7: moving an end-of-line comment is always rejected.**
   - Scribe bans end-of-line comments, so the text campaign must move them above their line.
   - For `x := 1 // why`, the anchor is the next statement's token. Above the line, it is `x`, which can lie outside the block's anchors. The proof fails, and the block is stuck after two tries.
   - D6 gives no kind for end-of-line comments.

3. **MEDIUM, D9: the "highest growth seen" can shrink blocks without limit.**
   - Case: a one-file 1 KB block grows by 8,000 tokens of prompt handling and output, so growth is 8 tokens per byte.
   - The next `divide` gives Haiku blocks of about 7 KB in place of 40 KB, and a maximum never comes back down.
   - "Source bytes" is also undefined for a file whose anchors are split over several blocks: whole file or spans.

4. **MEDIUM, D10: a foreign write is missed when the owner settles first.**
   - Worker A writes a comment in B's file at an anchor B owns. B settles and commits it. A then settles: A is rejected, but putting the file back to `HEAD` keeps A's text, and B is no longer claimed, so it is not rejected.
   - Fix: A's rejection also reopens a block that settled after A's write.

5. **MEDIUM, D13 and D14: the fixing block has no defined path.**
   - Its lead has ended, its errors can span both docstring kinds, and a red gate's failures can span several areas.
   - The record names no kind, model, anchors, spawner or claim for it.
   - It is also unsaid whether the area has the passing verdict D17 needs before or after the fix.

6. **MEDIUM, D14: the rename session has no launch verb and no accepted way to commit.**
   - `lead` takes an area, and `settle` takes a block. The session has neither, so nothing reads back its model or skills.
   - This contradicts the PATTERN entry's "a block lands only by `settle`".

7. **MEDIUM, D14: the name rule blocks ordinary code work in Go.**
   - `code` and `test` are separate kinds, so a package's in-package tests are always outside a code block.
   - Every unexported helper a test calls is then "used outside the block's files", and its change becomes a rename request. The one closing session gets most of the renames.

8. **MEDIUM, D6 and D7: nothing finds a missing docstring.**
   - `divide` must send missing docstrings to `docstring_long`, but D11's reader yields only tokens and comments, not declarations. The record names no source. Quarry lists symbols with their doc text and start.

9. **MEDIUM, D3 against D10 and D16: the coordinator is told to edit files it may not edit.**
   - D3 says it "edits no repository file itself". D10 has it deal with unexplained dirty files, and D16 leaves it the other conflicts.

10. **MEDIUM, D10 step 3: the formatter can break the proof.**
    - On a file not formatted before, a formatter such as ruff can change tokens, for example quotes or a trailing comma, or comments outside the anchors. A good block then fails step 4 on every try.
    - Fix: format only when the base text is already clean under the formatter.

11. **LOW, D12: two pilot steps lack a mechanism.** `redo` takes an area, but the pilot has none. No verb or named writer produces the checklist file.

12. **LOW, D15: reused block ids would count as settled.** `divide` replans blocks, and an old commit trailer counts by id. State that ids are never reused.

13. **LOW, D17: a passed `finish` does not lapse.** A `refresh`, `redo` or commit after it leaves `sampler-done` open on unproven work. Tie the pass to the `HEAD` it judged.

14. **LOW, D10: "back to `HEAD`" does not cover a new file.** A rejected code block's new file is not in `HEAD` and must be removed.

15. **LOW, D4: the lead's output file is not named.** The shuttle run needs at least one output file and ends as done only when it exists.

**Walkthrough list**

| Decision | Case | Purpose met |
|---|---|---|
| D1 | `next` run in an ordinary worktree | yes |
| D2 | `file` with no flags | yes |
| D3 | session reads body, then `spec` | yes, except finding 9 |
| D4 | one lead, one area | yes, except finding 15 |
| D5 | `set agent=sonnet[medium]` after the pilot | yes |
| D6 | file with short, long and missing docstrings | no, finding 8 |
| D7 | two passes over one file | yes alone; no after `refresh`, finding 1 |
| D8 | Haiku worker that skips a skill | yes |
| D9 | recalibration from a small block | no, finding 3 |
| D10 | A writes in B's file, B settles first | no, finding 4 |
| D11 | end-of-line comment moved up | no, finding 2 |
| D12 | pilot, objection, second pilot | partly, finding 11 |
| D13 | area with 3 errors per hundred | partly, finding 5 |
| D14 | rename of a helper its test calls | no, findings 6 and 7 |
| D15 | crash between commit and state write | yes, given finding 12 |
| D16 | clean merge of a changed file | no, finding 1 |
| D17 | commit after `finish` | no, finding 13 |
| D18 | 30-line block cut to 20 | yes |
| D19 | new line with a backticked package name | yes |
| D20 | glossary lines read against the farm line | yes |

**Tool calls**

- One search of recent subagent transcripts for `<synthetic>` model entries, which would fail D8's "every assistant message" check. My context lacked whether subagent transcripts hold them. None were found, so I raise no finding.
