---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/heddleengine/overview_test.go:618
    summary: TestRenderBoltFiles takes the expected order of the index sections from targetViews, the same table overviewText iterates, so a reordered or dropped view passes by construction
    fix: "In TestRenderBoltFiles, replace the `for _, view := range targetViews` loop that checks the index headings' order with a loop over a literal list of file names in the order the index must show them: AgentFilesFileName, SessionPromptsFileName, OrchPromptFileName, BoardPolicyFileName, ClaudeSettingsFileName, building each heading as \"\\n## `\" + name + \"`\\n\" and keeping the strictly-increasing index check. Unverified: that the test still fails once the code it covers is broken; check it by swapping two rows of targetViews."
    origin: lens:code-tests
  - id: F2
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md
    summary: The change description says each file opens with a pointer back to HEDDLE.md, but ORCH.md's intro points only to SESSION-PROMPTS.md and names no HEDDLE.md
    fix: "In _lym/landing/summary.md, under ## The files, change \"Each file opens with what it shows and a pointer back to `HEDDLE.md`.\" to \"Each file but `ORCH.md` opens with what it shows and a pointer back to `HEDDLE.md`; `ORCH.md` keeps its own intro, which points to `SESSION-PROMPTS.md`.\" (orchPromptIntro at internal/heddleengine/orchprompt.go:16-26 names SessionPromptsFileName and no OverviewFileName.)"
    origin: handler
  - id: F3
    severity: NIT
    class: consistency
    location: pattern/PATTERN-heddle-instructions.md:18
    summary: The operator-layer bullet still says only HEDDLE.md leaves that layer out, while every file BoltFiles lists now leaves it out and HEDDLE.md shows no entry text
    fix: "In pattern/PATTERN-heddle-instructions.md line 18, replace \"`HEDDLE.md` leaves it out\" with \"the files `heddleengine.BoltFiles` lists leave it out\", keeping the rest of the sentence."
    origin: lens:code-affected-set
---

### [LOW] Index section order is asserted against the table that produces it

**Location:** `internal/heddleengine/overview_test.go:618`
**Issue:** The order check walks `targetViews` to build the expected headings, and `overviewText` (`overview.go:129`) walks the same table to write them.
Reordering or dropping a view changes both sides, so the check cannot fail on such a change, while the change description claims the test "pins the index sections in order".
The one-file-per-target check above it does read `targetTable` independently, so dropping a view's targets is still caught; only order and a view's removal with its targets moved elsewhere slip through.

### [LOW] Change description claims every file points back to HEDDLE.md

**Location:** `_lym/landing/summary.md`
**Issue:** `viewIntro` (`targetviews.go:26-28`) gives the four new files a pointer to `HEDDLE.md`, but `ORCH.md` renders `orchPromptIntro` (`orchprompt.go:16-26`), which points to `SESSION-PROMPTS.md` and names no `HEDDLE.md`.
The description's sentence "Each file opens with what it shows and a pointer back to `HEDDLE.md`" is therefore not borne out for `ORCH.md`.

### [NIT] PATTERN background names only HEDDLE.md as leaving the operator layer out

**Location:** `pattern/PATTERN-heddle-instructions.md:18`
**Issue:** The sentence is still true but now names one member of a set: `readBoltLayers` (`overview.go:94`) reads no operator layer for every view, and `heddleengine/doc.go` already says "The files leave the operator layer out".
The rest of the diff's doc edits speak of the whole file set.

## Rejected

- Focus 1, `SESSION-PROMPTS.md` as unrequested scope: not a defect. The idea's lead rule is one file per thing a reader looks for, and once `HEDDLE.md` stops rendering bodies, entries aimed at `claude-prompt`, `codex-prompt` and `agents-prompt` would show in no file without it; the change description names it as a design decision.
- Focus 2, a target left out of every file: `targetViews` covers every non-shared row of `targetTable` (`claude-file`, `codex-file`, `claude-settings`, `board-policy-skill`, `claude-prompt`, `codex-prompt`, `orch-prompt`), and `TestRenderBoltFiles` reads `targetTable` to fail a new row no view shows.
- Focus 3, index content: each row carries order, source (the layer) and slug, rows follow `layers.Ordered()`, and a shared entry gets a row in every section whose targets it reaches, as the test pins for `shared-rules`, `prompt-notes` and `split-rules`.
- Focus 4, writers out of step: the board sync stages with `git add -A` (`gitrepo.StageAllAndCommit`), the replayer claims every listed file, and the reconcile snapshots each listed file, recording nil for an absent one so `restoreConfig` (`walk.go:802-816`) removes a file the failed walk created.
- Focus 5, the panic in `boardPolicyBody`: `fileText` (`render.go:354-375`) reads the anchor only for `claude-file` and `codex-file`, so the error is unreachable for the skill target; a panic on that programmer error matches the repository's fail-loud rule and the existing `encodeMember` panic (`overview.go:425`).
- Index lists an `ORCH.md` section when no orch role reader is installed and the file is not written: only a test binary lacks the reader, since `cmd/lym/main.go:361` always installs it.
