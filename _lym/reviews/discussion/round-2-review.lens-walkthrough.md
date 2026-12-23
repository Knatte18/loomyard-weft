```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case (lens: walkthrough).

**Decisions, case, result**

- D1: `next` run outside a rewrite worktree refuses and names `lym rewrite file`. Met.
- D2: `file --slug foo` with no `--campaign`. Broken: one slug, two tasks (W5).
- D3: the entry body goes through Record-Write into the record, which the sampler reads, then runs `lym rewrite spec`. Met. `BoardRecord` copies the body verbatim.
- D4: a lead's turn ends while its workers run, and the shuttle run holds because no output file exists. Met.
- D5: `set` changes a target after the pilot, and `divide` replans only unclaimed blocks. Met.
- D6: a file with short, long and missing docstrings gets two blocks. Met.
- D7: two passes over one file, the first deleting a comment at a token the second holds; `settle` recomputes the anchors. Met.
- D8: a Haiku worker that loads its skills, edits and ends. Met. Haiku subagent transcripts here (2.1.337 to 2.1.357) carry model and `effort` on every entry counted.
- D9: the first Haiku block takes about 44 KB, then the pilot recalibrates. Met.
- D10, text block: claim, edit, settle, commit. Met on outcome; step 6 is costly (W2).
- D10, rename block: completeness has no defined file list. Broken (W1).
- D10, foreign write: both settle orders reject the victim's block. Met.
- D10, usage limit: a worker stopped by a limit goes through `settle --ended`. Met.
- D11: an end-of-line comment moved above its line. Met.
- D12: a code pilot with a test block, and a comparison of two models. Met.
- D13: above the limit, `redo`, new draw; and errors below the limit, repair, pass. Met.
- D14: a red gate, a repair block, a new gate. Met. For a rename block, see W1.
- D15: a pause kills the `lead` calls; `status`, then `lead`, resumes the session. Met. A crash between commit and state write is also met.
- D16, text: one clean and one conflicting parent change. Met.
- D16, code: a package whose file the rewrite had split. Unclear (W3).
- D17: leave out an area, then the last refresh. Broken in one case (W4).
- D18: a 30-line docstring cut to 20 lines is no finding. Met.
- D19: a comment naming a type from its own signature is no finding. Met.
- D20: seven glossary lines. Met.
- Added entry (arbiter): its replacements have not been made. Not met (W6).

**Findings**

**W1. MEDIUM, design, `decision-record.md:246` (with 255-265 and 382-386, 416-419)**
- Summary: a rename block cannot be shown to pass D10's completeness check, because nothing says which files it lists.
- Check 1 needs the last message to list "every file of the block" and "every file was read". The only file set given for a rename block is "every file of the campaign's scope", for ownership.
- Read literally, the worker must Read thousands of files. Read narrowly, only the files the request names count, and the changed uses go unchecked.
- With `language.rename_tools` the changes come from a shell command, which counts as neither a read nor a write, so a correct tool-made rename has no Read calls for the files it changed.
- Two rejections make the block stuck, and `finish` needs every approved rename settled or dropped.
- Fix: state that a rename block's list is the files it changed, taken from git at settle, and that the read requirement does not apply to files changed by a rename tool.

**W2. MEDIUM, design, `decision-record.md:253`**
- Summary: `settle` runs `lint-comments` against the merge base under the rewrite's lock, and that lint reads every file changed so far, not the block's files.
- Evidence: in `internal/commentlint/lint.go`, `lintChanges` loops over all changed files. In `internal/commentlint/diff.go`, `readChange` runs one `git show` per file.
- Late in a text campaign of the earlier run's size (3,255 files), each settle starts thousands of git processes while every other `next` and `settle` waits on the lock. I did not time it.
- D18's "base text of any file the diff changes or deletes" also needs those base texts.
- Fix: state that `settle` lints only the block's files, and how the moved-text lookup gets its base texts without a process per file.

**W3. MEDIUM, design, `decision-record.md:485-487`**
- Summary: `refresh` does not say what happens to a file the rewrite created in a package the parent changed.
- Case: a code block splits `a.go` into `a.go` and `b.go`, and the parent then changes `a.go`. `refresh` restores the parent's `a.go`. `b.go` has no parent version, and the text covers only files the parent added or removed.
- If `b.go` stays, the package has duplicate declarations. D13's `redo` states the removal; D16 does not.
- Fix: add that `refresh` removes files the rewrite created in a package it resets.

**W4. LOW, design, `decision-record.md:485` against 515-517**
- Summary: a refresh reopens the blocks of an area the operator left out.
- D16 makes the blocks of every campaign file the parent changed pending, and D15 lets a later `refresh` commit override the settled state. Nothing exempts a left-out area, so `finish` fails until the operator leaves it out again.
- Fix: state that a left-out area's files take the parent's version and stay left out.

**W5. LOW, design, `decision-record.md:47`**
- Summary: `--slug` is passed through to the board, but without `--campaign` the verb files two tasks and one slug cannot name both.
- Fix: say how the second slug is formed, or refuse `--slug` without `--campaign`.

**W6. MEDIUM, consistency, `decision-record.md:650-652`, also 545 and 573; `support-log.md:135`**
- Summary: the added entry's edits are not in the files.
- The open risk still asks the parent whether 1.1.0 is the awaited version. D18 and D19 still say "Scribe 1.1.0" instead of naming commit 9b33f03. The ledger line still reads "open".
- The entry (592-611) prescribes the replacement for each.

W1's passage is text round 1's fix for F2 changed. I rate none of these BLOCKING.

**Tool calls**

1. Tallied model and effort on Haiku subagent entries in this machine's transcripts: my context had the claim for assistant entries but no reading for Haiku.
2. Searched for Record-Write and read matches in `internal/loomshed/recordwrite.go`: D3 depends on the body being copied, and the manifest did not cover that file.

No throwaway repository was created.
