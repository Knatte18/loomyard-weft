---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/websterengine/recoverbatch.go#PersistRecoveryTerminal
    summary: For a batch that went stuck and then recovered, the persisted digest keeps only the recovery report's renames, so a resumed Master's progress lines omit renames the first attempt made and record-batch already applied to later cards, while the stencil calls the lines that batch's lists.
    fix: "Choose one. (a) Accept the gap: the persisted digest records the last attempt only; then qualify contracts/stencils/webster/webster-template-master.md:71 so it says the indented lines carry the batch's last recorded attempt. (b) Keep every attempt's renames: in PersistRecoveryTerminal, before `bs.Digest = digest` (recoverbatch.go:826), prepend to digest.Renames each entry of the prior bs.Digest.Renames whose Old is not already listed, and add a recoverbatch test row in which a stuck digest with one rename is recovered done with another and the persisted digest holds both. Unverified: whether the recovery strand is told to re-list earlier renames; webster-prefix-recovery.md shows no such rule."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/render.go:580
    summary: "A failed batch, whose digest failBatch writes with no lists (batchfail.go:141-146), renders three `none` lines though no list was computed, so `none` does not always mean computed and empty."
    fix: "In RenderProgress change the guard `if bs.Digest != nil` to `if bs.Digest != nil && bs.Status == DigestStatusDone` (DigestStatusDone is in scope in package websterengine, runplan.go:51). Change the doc comment line \"A terminal batch with a recorded digest lists three things...\" to \"A done batch with a recorded digest lists three things...\". In contracts/stencils/webster/webster-template-master.md:70 change \"Under a terminal batch's line\" to \"Under a `done` batch's line\". In TestRenderBatchLists add a row with a terminal `failed` batch whose Digest holds Reasons only, expecting the bare `NN-slug: failed` line. Update the matching bullet in _lym/landing/summary.md."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/render.go:595
    summary: A rename's Old, New or Reason is unchecked report text that can hold a newline, which breaks out of the indented block and can read as another batch's status line; ParseReport never checks reason (runplan/report.go:103-106).
    fix: "In progressDigestLines, render each field through `strings.Join(strings.Fields(value), \" \")` so a rename's Old, New and Reason each print on one line, as RecoverAwait already flattens LastMessage (recoverbatch.go:929). Add to the TestRenderBatchLists row's first batch a rename whose Reason holds a newline, expecting it on one line."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-template-master.md:131
    summary: The stencil still says the record-batch digest is the only implementer output the Master ever sees, while the diff now hands it the same lists through the Progress section's indented lines and tells the summary to use them.
    fix: "At webster-template-master.md:131 change \"this is the only implementer output you ever see, by design\" to \"this, and the indented digest lines under your Progress section, is the only implementer output you ever see, by design\"."
---

### [LOW] Multi-attempt batch keeps only its last attempt's renames

**Location:** `internal/websterengine/recoverbatch.go#PersistRecoveryTerminal`

**Issue:** record-batch runs the post-batch pass with `report.Renames` whatever the report's status (`recordbatch.go:582`), so a stuck attempt's renames rewrite later cards. `PersistRecoveryTerminal` then replaces the digest with the recovery digest (`recoverbatch.go:826`), whose renames are the recovery report's alone. A Master that drove both attempts saw both digests; a resumed Master reads only the second through the new progress lines. The persistence limit predates this diff, but the stencil's new sentence at `:71` presents the lines as the batch's complete lists. Whether to widen the digest or accept and qualify is the author's call, so it is filed as `decision`.

### [LOW] Failed batch prints `none` for lists never computed

**Location:** `internal/websterengine/render.go:580`

**Issue:** The digest lines are guarded only by `bs.Digest != nil`. `failBatch` writes a digest with `Batch`, `Status`, `HeadSHA` and `Reasons` only, so a `failed` batch shows `scope guard deviations: none` and the rest, which the stencil defines as "the digest lists none". The summary uses only `done` batches' lines (`webster-template-master.md:355`), so restricting the lines to `done` loses nothing.

### [LOW] Rename text can break the indented block

**Location:** `internal/websterengine/render.go:595`

**Issue:** `ParseReport` checks only that a rename's `old` and `new` are non-empty and differ; `reason` is free YAML text and a block scalar can span lines. Rendered into the progress section, a newline ends the indented line and what follows sits at column zero, where a `NN-slug: status` shape reads as another batch. Departures cannot carry a newline (`gitwrap.go:545` splits trailers per line), and deviations are worktree paths.

### [LOW] "Only implementer output" sentence contradicts the new source

**Location:** `contracts/stencils/webster/webster-template-master.md:131`

**Issue:** The "Read ONLY the digest fields" section closes by saying the record-batch envelope is the only implementer output the Master ever sees. Lines 70-71 and 355 now give it the same lists from the Progress section for batches an earlier session recorded, so the two passages disagree.

## Rejected

- code-correctness F3 (`none` for a scope guard that could not run, or an empty `StartSHA`): the persisted digest carries the same empty list a live Master reads from the record-batch envelope, so the diff renders the recorded information faithfully; the gap is in what the digest records, which predates and lies outside this change.
- code-correctness F5 (empty rename reason renders `()`): readable and unambiguous; no reader acts differently on it.
- code-correctness F1's MEDIUM severity: lowered to LOW, since the case needs a stuck-then-recovered batch in an earlier session and the loss predates the diff, which only surfaces the persisted record.

Holistic checks with no finding: the change takes the first route the board entry offers and builds it whole; the `Root-Cause:` trailer names the renderer defect the diff removes; the `two-way` door holds, since only prompt text changes and no record format, config meaning or outward push does; `doc.go`'s Digest persistence section still holds; a gate failure's summary rewrite in a resumed session keeps the progress lines in the prompt it was spawned with; the change description's claims match the diff.
