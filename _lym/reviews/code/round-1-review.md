---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/board.html:281
    summary: The viewer page's isRunStatus accepts a status only when it splits into exactly two parts, so an entry at the implementer row reading running · Weave · Weaver counts as not run-held and the page offers Release on it, which the server then refuses.
    fix: "In internal/boardengine/board.html, function isRunStatus (line 281), change the test `parts.length === 2 && parts[0] !== '' && parts[1] !== ''` to `parts.length >= 2 && parts[0] !== '' && parts[1] !== ''`, so the page counts a run status the way boardengine.RunStatusProducer does, on its first two fields. The caller at line 573 then offers no Release on an entry at the Weave row. Unverified: whether any test renders board.html, since none turned up."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/doc.go:283
    summary: The drift package doc still names the default fix route as `--to Webster`, while fixRoute now returns the Weave row.
    fix: "In internal/driftengine/doc.go line 283, change `// otherwise `--to Webster`.` to `// otherwise `--to Weave`.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:215
    summary: The run-status form is still described as two fields only, in the boardengine package doc, the loomcli package doc and docs/overview.md, though the loom write now shows the implementer as a third, display-only field at the implementer row.
    fix: "In internal/boardengine/doc.go after line 216 (`RunStatus composes that form and IsRunStatus recognizes it.`), add the line `// RunStatusShowing composes the same form with a display-only detail after the producer, \"<state> · <producer> · <detail>\", which RunStatusProducer leaves out of the producer.` In internal/loomcli/doc.go after line 36 (`Each status transition writes ...`), add `// At the implementer row the status also shows the run's active implementer: `running · Weave · Weaver`.` In docs/overview.md after line 1519 (`Every run transition before that writes the board task's status as ...`), add the indented line `  At the implementer row it also shows the run's active implementer, as `running · Weave · Weaver`.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/decision.go:1598
    summary: The reworded replace refusal speaks of each fresh implementer prompt but still names every Webster session and Webster's inline notice, though Weaver's strands at the Weave row are affected the same way.
    fix: "In internal/loomcli/decision.go line 1598, in the refusal text, replace `every Webster session spawned later` with `every implementer session spawned later` and `whose notice reaches Webster inline` with `whose notice reaches the implementer inline`. The test row AtAWeaveRow in internal/loomcli/decisionreplace_test.go asserts none of the replaced words, so it needs no change."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/loomyard-overview.svg:101
    summary: The overview diagram's pipeline box between Plan and Parent-Align still labels the row Webster.
    fix: "In docs/loomyard-overview.svg line 101, change the text `Webster` to `Weave`."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/loomcli/status_test.go:417
    summary: The subtest name HandbackForWebster still names the old row while its row now drives loomshed.NameWeave.
    fix: "In internal/loomcli/status_test.go line 417, rename the table row's name `\"HandbackForWebster\"` to `\"HandbackForWeave\"`."
---

The diff renames the implementer row to `Weave` and shows the run's active implementer beside it on the board and in the batten overview.
That matches the amended entry, and it honours the narrowed-scope entry: `internal/loomengine/tapestry.yaml` changes only a comment, no config key or file moves, and the change description names no hand moves.
The code-correctness lens ran every changed path and found none wrong.
`RunStatusProducer` returns the row alone for a three-field status.
Every Go reader of the producer goes through it, so run holds, plan-ahead, peers and the orch refusal still see `Weave`.
A failed implementer lookup falls back to the setting's implementer, or to the row alone in the overview when the worktree does not resolve.
Timing places both `Weave` and a landed run's `Webster` history row under the implementer phase, and tapestry inherits jacquard's families.
The Root-Cause trailer on the display commit names the defect the diff removes: the status carried only the recipe row's name, and nothing read the active implementer.
No test assertion was widened or dropped.

### [MEDIUM] The board viewer page offers Release on an entry at the Weave row

**Location:** `internal/boardengine/board.html:281`

**Issue:** `isRunStatus` splits on ` · ` and requires exactly two parts.
The new status `running · Weave · Weaver` splits into three, so the page counts the entry as not held and shows the Release action at line 573.
`boardserve/write.go:194-196` refuses that release, so the page offers an action that always fails at the implementer row.

### [LOW] The drift package doc names the old fix route

**Location:** `internal/driftengine/doc.go:283`

**Issue:** The doc says the route is `--to Webster` when the rows hold neither writer row, while `fixRoute` returns `weaveRow`.

### [LOW] The run-status form docs describe two fields only

**Location:** `internal/boardengine/doc.go:215`

**Issue:** `boardengine/doc.go:215-216`, `loomcli/doc.go:36` and `docs/overview.md:1519` define the status as `<state> · <producer>`.
None of them mentions the display-only third field that `RunStatusShowing` writes at the implementer row.

### [LOW] The replace refusal still names one implementer

**Location:** `internal/loomcli/decision.go:1598`

**Issue:** The refusal now says "each fresh implementer prompt", but it still warns about "every Webster session" and "reaches Webster inline".
At the Weave row the run may be Weaver's, whose strands get the entries inline too.

### [NIT] The overview diagram labels the row Webster

**Location:** `docs/loomyard-overview.svg:101`

**Issue:** The pipeline box between Plan and Parent-Align still reads `Webster`.

### [NIT] A subtest name keeps the old row name

**Location:** `internal/loomcli/status_test.go:417`

**Issue:** The row `HandbackForWebster` drives `loomshed.NameWeave`.

## Rejected

- Code-scope's F2, that the weaving-glossary `weaver` row drops "a board note (F13) for a" with nothing asking for it: the clause the diff adds, "Either runs the `Weave` row", would contradict a row that still called Weaver a board note, so the new clause forces the edit.
- Code-scope's F1 is the same defect as F2 above, so it was merged there.
- Code-tests' aside that the `childImplementer` field comment says "a test replaces it" though no test does: the sibling seam fields carry the same wording for the same hook, and the comment states a test seam, not a claim about any one test.
- Test fixtures that still use `"Webster"` as a row or producer name in `battenshed`, `landingshed`, `arbiterstop`, `boardengine` and `dobbyengine`: each uses the name as an arbitrary row, and none of the behaviours tested is keyed on the implementer row's name.
- The change description's blast radius `loom`: the row rename and the shown implementer both act through loom's status writes, and every Go reader of the board status reads the row alone, so the one word covers what the diff can break.
