---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: contracts/stencils/darn/darn-fragment-report.md:38
    summary: "The passage sends every operator-run program to `.scratch/`, where the shipped `lym-build-places` rule bans building or compiling anything, so a compiled program cannot be run as told"
    fix: "In the operator-run passage of contracts/stencils/darn/darn-fragment-report.md, keep `.scratch/` for a program that runs without a build, such as a shell script. For a program that must be built, such as a Go probe, tell the writer to commit it on the task branch for the operator's run and to delete it in a later commit once the output is in, so that the finished branch holds the report alone. Word the `Commit no raw data, extracted table or one-off script` sentence in the same file so that it admits this one temporary commit. Keep the lines that give the parent the program's absolute path and command. Leave the `lym-build-places` entry in internal/heddleengine/shipped.json as it is."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: scope
    location: docs/research/codex/v2/codex-v2-p1-bench-2026-10-27/report.md:143
    summary: "Reading block v2, the treatment four benches measure, is quoted in no surviving report; its text went with the deleted `block-v2.md` files"
    fix: "At line 143 of docs/research/codex/v2/codex-v2-p1-bench-2026-10-27/report.md, after `Block v2 is as the entry gives it, written once.`, quote the seven bullets of block v2 word for word from `git show 81f3798b9:docs/research/codex/v2/codex-v2-p1-bench-2026-10-27/data/prompts/block-v2.md`. In docs/research/codex/v2/codex-v2-p2-bench-2026-10-27/report.md (line 147) and docs/research/codex/v2/codex-v2-p4-bench-2026-10-27/report.md (line 160), and where docs/research/codex/v2/codex-p2-gap-texts-bench-2026-10-27/report.md (line 138) and docs/research/codex/review/codex-code-review-bench-2026-10-28/report.md (line 94) name block v2, add that the p1 bench report quotes it, with a relative link to that report. Quote it once only."
    origin: handler
  - id: F3
    severity: LOW
    class: scope
    location: docs/research/glyph/glyph-audit-2026-10-17/report.md:72
    summary: "The report still embeds about 1,200 lines of raw `forkaudit.sh` output, with one row per fork and per missed file, which is the extracted data the task removes"
    fix: "In docs/research/glyph/glyph-audit-2026-10-17/report.md, below the new Summary, delete the `Project directories matched` list, the `## Per-fork` section, the `### Span entries by class, per fork` section and the `### Missed-file list` section. Keep the pooled sections: Samples, Pack use, Arm comparison, Exploration quartiles, `### Span entries by class, pooled per arm`, `### Missed files by arm` and Plan glyph use. Change the opening sentence that calls everything from `Generated` on the raw output, so that it says the pooled tables of that output are kept, and add that commit `81f3798b9` last held the whole output, under `docs/research/glyph/glyph-audit-2026-10-17/`."
    origin: handler
---

The diff does what the board entry asks, with three gaps.
Every report is kept, and the only files left that are not markdown are the three `reed/typing-lag` test files, whose study is open and still needs them.
Every data folder the reports name exists at `81f3798b9`.
No surviving file outside `docs/research` names a deleted path.

What I checked by running or comparing:

- `lym gate test` on `internal/lymcwd`, `internal/fslink`, `internal/retroengine`, `cmd/lym`, `contracts/stencils`, `internal/darnengine` and `internal/retrocli` ran tier 0 only: 993 passed, 26 skipped, none failed.
  That covers the loosened link scan, the three allowlists and the changed retro assertion.
- The group means and `relevant.md` shares added to `plan-writer-audit-2026-10-24` match the deleted `results.md`.
- The summary added to `glyph-audit-2026-10-17` matches the deleted `README.md`.
- The retro commands work as written: `retro.sh` makes `.scratch/retro` before it reads any run, and the later `-out` overrides the one in `tokencount.sh`.
- The `Loosened-Check:` line is accurate: no `data/` directory is left under `docs/research`.

### [MEDIUM] An operator-run program is sent to a place where nothing may be built

**Location:** `contracts/stencils/darn/darn-fragment-report.md:38`
**Issue:** The old text had the writer commit a program the operator runs.
The new text says "write the program under `.scratch/`" and hands over its path and command.
The shipped `lym-build-places` entry in `internal/heddleengine/shipped.json` says of `.scratch`, `.lym` and `_lym`: "never build, restore or compile anything under them", and gives the reason that "A build under the `.scratch` link sees each project under two paths and fails."
A shell script is unaffected.
A Go program, which the deleted Landlock and account-directory probes were, must be compiled to run, so the writer gets two shipped instructions that contradict each other.
I read both texts and did not try a build under `.scratch`, since the rule forbids it.

### [MEDIUM] No report says what reading block v2 is

**Location:** `docs/research/codex/v2/codex-v2-p1-bench-2026-10-27/report.md:143`
**Issue:** The board entry asks that a report which pointed at a deleted file stand alone.
The three `codex-v2-*` benches measure block v2, and the gap-texts bench builds on it.
Each used to point at a `block-v2.md` or `block-v2-gap.md` file.
They now say only that the block is "as the entry gives it" or "word for word as the board entry gives it".
The reports mention single clauses, such as the every-reader one, but none gives the seven bullets.
The code-review bench describes its own block as a rewording of block v2, so it depends on the same missing text.
Block v1 has no such gap, because the tuned-prompt bench describes its content.

### [LOW] One report is still mostly raw tool output

**Location:** `docs/research/glyph/glyph-audit-2026-10-17/report.md:72`
**Issue:** The rewrite moved the audit's summary into `report.md` and kept the raw output below it, which the report itself calls "the raw output of `tools/forkaudit/forkaudit.sh`".
The file is 104 KB and 1,317 lines, with 844 table rows, by far the most of any report.
Most of them are rows per fork and per missed file, plus a list of project directories that carries old task names.
That is the extracted data and the search noise the entry sets out to remove.
The findings rest on the summary and the pooled tables, so the report loses nothing it uses.

## Rejected

- The model benches say their diffs' "tests can run later" although the diffs are deleted: both reports name the commit and folder that hold the diffs, and neither study's open status depends on running them.
- `tokencount.sh` fails if `.scratch/retro` does not exist: `retro.sh` runs first and makes the directory before any step that can fail on a run.
- `test-time-measure-2026-11-27` says 22 calls waited for a slot, while a plain count of its deleted table gives 30: the sentence predates this diff, which only cut the file reference after it, and the report's own rule for counting a wait is not stated.
