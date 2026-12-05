---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/notebooklint/changed.go#LintCommitRange
    summary: The lint reads each changed notebook's raw HEAD blob, so a notebook stored through git LFS or another clean filter is a permanent not-JSON finding that the strip verb cannot clear
    fix: "Read the notebook at HEAD with the repository's filters applied, the form a checkout gives. In internal/gitrepo/treereads.go, add a Repo method beside FileAt that runs `cat-file --filters HEAD:<path>` through runChecked and returns the content, found and error as FileAt does. In LintCommitRange, call that method in place of repo.FileAt(\"HEAD\", path). Unverified: that the hermetic test environment has git-lfs installed. A test row for an LFS pointer needs it, so pin the filtered read with a plain clean or smudge filter set in the test repository's .gitattributes and config, never with LFS."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/notebooklint/notebook.go#codeCells
    summary: An nbformat 3 notebook keeps its cells under worksheets[].cells and its count under prompt_number, so a changed v3 notebook with outputs passes the lint and is never stripped
    fix: "In parseNotebook or holdsOutputs, report a notebook whose top-level nbformat is below 4 as a problem of its own, such as `nbformat 3 notebook; upgrade it to nbformat 4 before committing it`. Have stripOutputs return that same error, so the gate names the notebook and the strip refuses it. Leave the v4 path unchanged. Add a row to TestStripOutputs for a v3 notebook expecting the error."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/stripnotebooks.go:126
    summary: When a write fails partway, StripChanged returns the notebooks it already rewrote, but the verb drops that list and reports only the error, so the caller cannot tell which notebooks changed
    fix: "In the err != nil branch of RunE, replace output.Err(...) with output.ErrFields(out, \"loom: strip notebooks in \"+c.env.WorktreeRoot+\": \"+err.Error(), map[string]any{\"worktree\": c.env.WorktreeRoot, \"stripped\": stripped}). Add one sentence to the Long help saying that a failed write still lists the notebooks already cleared under \"stripped\"."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/notebooklint/changed.go#WayForward
    summary: A not-JSON finding gets the same way forward as an outputs finding, the strip verb, and the strip refuses that same notebook
    fix: "Extend WayForward's text in internal/notebooklint/changed.go. Before the strip clause, say that a notebook named as not a notebook's JSON is first repaired or restored to valid notebook JSON, since the strip refuses it. Keep the strip command and its --base argument unchanged, so the round scenario's assertion on the command still holds."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:166
    summary: The recipe spec, and the matching doc comment at internal/shedrecipe/entries_gate.go:55-57, still call the verify merge base the base of the headroom lint alone, and of both lints in the darn form, though the notebook lint now runs from it too
    fix: "In contracts/specs/shed-recipe-spec.md lines 166-167, say that Env.VerifyMergeBase, when set, is the base of the headroom lint and the notebook lint, which run before the comment lint, and that under the darn form it is the base of all three lints, which that form requires. Make the same edit to the comment lines at internal/shedrecipe/entries_gate.go:56-57, which read `it requires env.VerifyMergeBase, the base of both lints in that form;` and `otherwise env.VerifyMergeBase is the base of the headroom lint;`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-slot.md:73
    summary: The new bullet sits under the self-check parity rule that a gate closure and its CLI self-check verb call the same package function, but it pairs the gate's LintCommitRange with the strip verb's StripChanged, and a strip is no self-check
    fix: "Reword the bullet so it claims no closure and self-check pairing. For example, the round and darn verify gate's notebook lint (`loomshed.NewVerifyGate`, told a merge base) runs `notebooklint.LintCommitRange`; it has no self-check verb, and its fixer verb `lym loom strip-notebooks` runs `notebooklint.StripChanged` over the same notebooks with the same check of a code cell's outputs and execution count."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/heddleengine/store_test.go:189
    summary: The new pinned row asserts the exact heading words of the shipped lym-notebooks entry, an assertion on static prose, when the table's levelOnly flag checks the level-two marker alone
    fix: "Change the row to {\"lym-notebooks\", \"agents-file\", \"## \", true}."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/notebooklint/changed_integration_test.go:517
    summary: The broken notebook sorts before the notebook with outputs, so the subtest that claims a refused strip rewrites nothing would pass even if StripChanged wrote each notebook as it went
    fix: "Rename work/broken.ipynb to work/zbroken.ipynb in the branch write, in the later write that repairs it, in the loop over the lean notebooks, and in the lint subtest's expected list, which becomes []string{\"work/edited.ipynb\", \"work/zbroken.ipynb\"}. Change the findings[1] check to findings[0], since the outputs finding now sorts first. Unverified: that the subtest fails once StripChanged writes inside its read loop."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names loomshed only, but the diff also ships an agents-file entry that every session's instructions carry, and a verify gate refusal that can stall every run touching a notebook in any hub project"
    fix: "In the change description's ## Merge danger section, change the line to `**Blast radius:** runs`."
---

### [MEDIUM] The lint reads the raw blob, so an LFS or filtered notebook is an unclearable finding

**Location:** `internal/notebooklint/changed.go#LintCommitRange`

**Issue:** `repo.FileAt("HEAD", path)` runs `git cat-file blob` with no filters (`internal/gitrepo/treereads.go:74`).
A notebook stored through git LFS has a pointer as its blob, so the lint reports "not a notebook's JSON".
`StripChanged` reads the smudged working-tree file, finds valid JSON and has nothing to fix.
The gate then fails every attempt.
The goal's own example is a Python repository whose notebooks run to gigabytes of figures, which is the kind of repository that uses LFS.

### [LOW] nbformat 3 notebooks pass the lint while holding outputs

**Location:** `internal/notebooklint/notebook.go#codeCells`

**Issue:** `codeCells` reads only the top-level `cells`.
An nbformat 3 notebook's outputs sit under `worksheets[].cells`, so the gate never names one and the strip never clears it.
The failure is silent.

### [LOW] The strip verb drops the partial list on a write failure

**Location:** `internal/loomcli/stripnotebooks.go:126`

**Issue:** `StripChanged` returns the notebooks it already rewrote together with the error (`changed.go:444-447`).
The verb emits only `output.Err`, so a working tree left partly stripped goes unreported.

### [LOW] The way forward for a not-JSON finding points at a command that refuses it

**Location:** `internal/notebooklint/changed.go#WayForward`

**Issue:** `notebookLintFindings` closes every finding with the strip command.
For a "not a notebook's JSON" finding, `StripChanged` fails on that same notebook (`changed.go:434-436`), so the way forward cannot clear the finding.

### [LOW] Stale merge-base wording in the recipe spec and the gate entry's doc comment

**Location:** `contracts/specs/shed-recipe-spec.md:166`

**Issue:** Both still describe `VerifyMergeBase` as the base of the headroom lint, or of "both lints" in the darn form.
`verifygate.go` now passes the same base to `notebooklint.LintCommitRange`, between those two lints.

### [LOW] The PATTERN-gate-slot pair bullet contradicts its section's rule

**Location:** `pattern/PATTERN-gate-slot.md:73`

**Issue:** The section's rule, at line 45, says the gate closure and its CLI self-check verb call the same package function.
The bullet pairs `LintCommitRange` with `StripChanged`, two functions, and `strip-notebooks` is a fixer verb, not a self-check.

### [LOW] The heddle store test pins the new entry's prose

**Location:** `internal/heddleengine/store_test.go:189`

**Issue:** The rubric's test-economy rule flags a new assertion on static prose.
The row is forced by the table's length check, but `levelOnly: true` meets that check without pinning the heading's words.

### [LOW] The refused-strip subtest cannot catch a partial rewrite

**Location:** `internal/notebooklint/changed_integration_test.go:517`

**Issue:** Paths are sorted before the read loop, and `work/broken.ipynb` sorts before `work/edited.ipynb`.
A strip that wrote each notebook as it went would still error before touching `edited`.
So the read-all-then-write behaviour that the doc comment and the change description claim goes untested.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric flags a blast radius that names less than the diff can break.
The shipped `lym-notebooks` entry goes into the agents file of every session that heddle renders.
The verify gate refusal reaches every round and darn run in any hub project that changes a notebook.
`loomshed` covers neither the heddle entry nor the runs the gate can stall.
The door stays `two-way`: a revert removes the entry and the gate step, and no record format changes.

## Rejected

- code-correctness NITs on `null` top-level JSON, trailing garbage after the object, and U+2028/U+2029 escaping were noted by the fork and not raised; I agree they change no outcome worth a fix.
- The code-scope lens raised no finding; every goal point is built and every change traces to one, which I confirmed against the record's `## Goal`.
- The missing `strip-notebooks` row in `arm_seed_test.go`'s never-refuses table is a single-case gap the rubric says is no finding.
