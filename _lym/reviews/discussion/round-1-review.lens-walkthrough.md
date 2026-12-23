```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case (walkthrough lens).

**Decisions walked**

- D1: `lym rewrite status` run in a non-rewrite worktree refuses and names `file`. Met.
- D2: `file` with no flags makes two drafts, and the text task depends on the code task. Met.
- D3: the entry body goes through Record-Write into the record, and the session runs `lym rewrite spec`. Met.
- D4: `lead A`, 20 workers, closing report, lead ends. Met for a first pass; not met for a second lead on the same area (F4).
- D5: change a kind's model after the pilot, then `divide`. Met.
- D6: a file with short, long and missing docstrings. Met.
- D7: a function with an end-of-line comment and no docstring. Not met (F5).
- D8: a worker that meets one API error and recovers. Not met (F6).
- D9: a 300 KB source file with Haiku work. Not met (F7).
- D10: a worker that reads its files through Bash, and a block rejected twice. Not met (F2, F8).
- D11: a doc file that already holds a dead relative link. Not met (F9). The Go token comparison itself holds.
- D12: a code-campaign pilot with one `test` block. Not met (F1).
- D13: area above the limit, `redo`, new sample. Met.
- D14: two waves, then one approved rename. The waves are met; the rename is not (F3).
- D15: crash after the commit and before the state write. Met. The lead continuation is not (F4).
- D16: refresh with one cleanly merged campaign file. Not met with the merge it names (F10).
- D17: `finish`, then `sampler-done`. Met. `--leave-out` after a rename is not (F11).
- D18: a block at an existing declaration grows from 12 to 18 lines. Met.
- D19: a changed comment in `internal/loomcli` that names its own verb. Not met (F12).
- D20: glossary text only. Met.

**Findings**

**F1. BLOCKING, design. D12 with D7 and D14 (`decision-record.md:145`, `:263`, `:276`, `:317-319`).** A code-campaign pilot can deadlock before approval.
- Before approval, `next` hands out pilot blocks only.
- D7 makes a package's `test` blocks wait for its `code` blocks.
- `divide --pilot` picks three blocks of each kind "spread over the tree". A pilot `test` block whose package has non-pilot `code` blocks can therefore never be handed out, and the `test` kind is never piloted.
- D14 also holds back blocks of later waves until `wave --green`, with no exception for pilot blocks spread over many areas.
- Fix: exempt pilot blocks from both orders, or pick the pilot's `test` blocks in packages whose `code` blocks are all in the pilot.

**F2. BLOCKING, design. D10 step 1 and step 3 (`decision-record.md:207-210`).** The checks "every file was read" and "the worker wrote only" are handed data the transcript does not carry in that form.
- In this worktree's own subagent transcripts, the tool calls were 153 Bash and 1 Read. Files were read through the shell.
- `internal/shuttleengine/claudeengine/audit.go`, `auditForkTranscript`, takes write paths only from Write, Edit and NotebookEdit. Bash commands are kept as raw strings.
- A worker that reads its files with `cat` or `sed -n` therefore fails completeness. After two such rejections a correct block is stuck.
- A file written by a shell command counts as "a dirty file no transcript explains", which blocks the area.
- Fix: require the Read, Edit and Write tools in the worker prompt and say so in D10, or define how Bash reads and writes are attributed.

**F3. BLOCKING, design. D14 rename blocks (`decision-record.md:321-323`) against D10 step 3 (`:209`, `:223`).** A rename done as prescribed cannot settle.
- The block uses the hub's `language.rename_tools`, which are shell commands, such as the rope script in `internal/langtable/languages.yaml`.
- The files that tool rewrites appear in no Edit or Write call. `settle` sees them as unexplained dirty files: it neither commits nor restores them, and the area cannot close.
- On loomyard, the first intended use, `lym config language --resolved` prints `rename_tools: []`. The record does not say what a rename block does with no tool. The key's own template text says a plan with a symbol rename is refused in that case.
- Fix: for a rename block, attribute every dirty campaign file to the block, since nothing else is claimed, and state the no-tool case.

**F4. MEDIUM, design. D15 (`decision-record.md:348-349`) with D16 step 2 and D4.** A second lead on an area whose first lead finished is refused.
- Lead A writes its closing report as output file "area A, attempt 1" and ends.
- `refresh` then reopens blocks in area A. Only `redo` raises the attempt, so `lead A` starts with the same output file.
- `lym shuttle run --help` states "The run is refused when one already exists at its start". The same run also reads as already done.
- The same happens when a lead closes with a stuck block that is later freed.
- Fix: raise the attempt whenever the previous lead's output file exists.

**F5. MEDIUM, design. D7 anchors (`decision-record.md:146-147`) with D11 (`:237`).** Adding a missing docstring shifts the anchor of an end-of-line comment.
- Case: `func f() { // note` with no docstring. The note's anchor is token `func`, order 0.
- The `docstring_long` block adds the docstring, which takes `func`, order 0. The note becomes order 1.
- If the note is not in the block, the proof finds an outside comment that is no longer identical at its anchor. It rejects correct work every time.
- The later `docstring_short` block that holds "`func`, order 0" now points at the new docstring.
- A comment at the end of a file has no next token, and the record gives it no anchor.
- Fix: give end-of-line comments an order series of their own, and define the end-of-file anchor.

**F6. MEDIUM, design. D8 (`decision-record.md:165-166`).** "Every assistant message ran on the model" and "carries the block's effort" reject any worker that met an API error.
- Claude Code writes a synthetic assistant entry for an API error, with model `<synthetic>` and no effort. The entry I read is in `agent-a2d49914360ae550c.jsonl`.
- 25 subagent transcripts on this machine hold such an entry. `claudeengine/activity.go` and `usage.go` already treat it as a special case.
- With up to 120 workers at once, rate-limit errors are likely, and two of them make a good block stuck.
- Fix: skip synthetic API-error entries in both checks.

**F7. MEDIUM, design. D9 (`decision-record.md:190-192`) with D7 (`:149`).** An oversized file's anchors "can be split over several blocks", but no rule gives a size for the split.
- Growth is always computed over the bytes of the whole file, "also when the block holds only some of a file's anchors". Every split block therefore gets the same prediction as the unsplit file.
- A 300 KB file predicts 20,000 + 375,000 tokens for each Haiku block, however few anchors it holds. The 75,000 target can never be met, and the file must be read whole under D10.
- Fix: state how many anchors a split block takes, and what happens to a file too large for the kind's model, such as moving it to another kind.

**F8. MEDIUM, design. D10 (`decision-record.md:218`).** After two rejections a block "is stuck, and the coordinator decides", but no verb acts on a single stuck block.
- `repair` takes an area's listed errors, files after a red gate, or a rename. `redo` takes a whole area or the pilot. `finish --leave-out` drops a whole area.
- `sample` needs every block of the area settled, so one stuck block holds up to 59 settled ones.
- Fix: let a verb reopen one stuck block, with its bound stated.

**F9. MEDIUM, design. D11's doc proof (`decision-record.md:252`).** "Every relative link resolves" judges the whole file, not the change.
- A doc file that already holds a dead relative link fails the proof whatever the worker does, unless the worker guesses a new target. It is stuck after two rejections.
- D17 runs the same proof again over every changed file at `finish`.
- Fix: fail only on a link that resolved before the block, or that the block added.

**F10. MEDIUM, design. D16 step 2 (`decision-record.md:361-366`).** The merge it names has already committed before `refresh` can act on a clean merge.
- `MergeIn` starts and concludes the merge in one call when there is no conflict (`internal/fabriccore/mergeflow.go:305-324`, `internal/fabricengine/merge.go:482-486`), with its own message.
- `refresh` must put the parent's version of cleanly merged campaign files into the tree and name the reopened blocks in the merge commit. On a clean merge both come too late.
- A follow-up commit would leave a crash window in which D15 still reads the reopened blocks as settled.
- Fix: say that fabric gets a merge that stops before its commit, or that a second commit carries the reopening and how a crash between the two is recovered.

**F11. LOW, design. D17 `--leave-out` (`decision-record.md:386-391`) after D14's renames.** Leaving out area X puts its files back to base.
- If an approved rename had changed a use of the name in X, the old name returns and the build breaks.
- The bound says only the named area is affected, and `finish` does not require a gate after it. Finalize's gate would catch the break, but late.
- Fix: refuse `--leave-out` for an area a rename block wrote in, or require a new gate.

**F12. MEDIUM, design. D19 (`decision-record.md:414-417`).** A command package's comments about its own verbs become findings.
- The exemption covers only "a file in the package that builds the program", which is `cmd/lym`.
- The verbs live in packages such as `internal/loomcli`. The header of `internal/loomcli/lintcomments.go` describes the package's own verb, and the gate blocks once such a line is changed to name `lym loom lint-comments` in backticks.
- Scribe 1.1.0 lets a docstring use the symbol's own names, so the lint is stricter than the rule it enforces.
- Fix: exempt a verb in the package that declares it, or limit the form to verbs of other modules.

**Tool calls**

1. Synthetic assistant entries in the engine code and in subagent transcripts, plus the resolved `language` config. The context showed neither an API-error entry nor the hub's `rename_tools` value.
2. Shuttle's output-file handling in `run.go`, and the merge flow's conclude step. The context held only the help text and the first 200 lines of `merge.go`.

I created no throwaway repository.
