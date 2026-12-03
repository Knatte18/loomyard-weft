---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/gatecli/run.go:218
    summary: "A `--gate` key that declares no `comments` lint, such as this hub's `darn-write`, the key issue #384 names, still lints no comments and prints nothing saying so, so the board's G3 ask is unmet for it"
    fix: "In `internal/gatecli/run.go`, at both `runLints` call sites (the no-tier path near line 95 and the lint step near line 218), when `request.gate != \"\"` and `cfg.Gates[request.gate].Lints` does not contain `gateslot.LintComments`, print one line through `printLine(request.stderr, ...)` saying the call did not lint comments and naming `lym loom lint-comments --base <base>` as the check, with the base `commentLintBase` returns (or `lym loom lint-comments` without `--base` when it returns \"\"). Pin the line with a row in the existing `TestGateTest_DiffBaseDerivation` step for a key with no lints. Then correct `_lym/landing/summary.md`: its opening says the `--gate` call linted comments against HEAD, which does not hold for a key with no `comments` lint; say what the call now prints for such a key."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/failurereport.go#commentLintBase
    summary: "commentLintBase takes the merge base with the local parent branch (gatecli parentMergeBase), while the darn gate takes loomcli taskMergeBase, the merge base with the merge record's MergedTip; after a parent merge the local parent can lag, so the key lints the parent's own comment lines and names a different --base than the gate's findings"
    fix: "In `commentLintBase`, read the run's merge record first, as `taskMergeBase` in `internal/loomcli/subjects.go` does: `landingshed.ReadMergeRecord(landingshed.MergeRecordPath(<loom scratch dir of location>))`, and when it is found with a non-empty `MergedTip`, return `fabric.MergeBase(record.MergedTip)`; fall back to `parentMergeBase` otherwise, and treat an unreadable record as absent. Unverified: whether `internal/gatecli` may import `internal/landingshed` and `internal/loomengine` (for `LoomScratchDir`) without an import cycle; gatecli imports neither today. If it cannot, move the merge-record read into a package both may import and have `taskMergeBase` call it too. Then the `internal/gatecli/doc.go` Lint steps text and the summary's \"the base the darn gate lints from\" hold."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "Merge danger calls the door two-way, but the diff changes what the config value `lints: [comments]` of a `gate.gates.<key>` entry means: from HEAD to the parent merge base, so a key that passed now fails on committed comments"
    fix: "In `_lym/landing/summary.md` under `## Merge danger`, set the line to `**Door:** one-way`, and leave `**Blast radius:** gate`."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:31
    summary: "The template's comment still says every lint step runs after the tiers against HEAD; the diff makes the comments step lint from the parent merge base inside a hub"
    fix: "In `internal/gateslot/template.yaml` line 31, replace \"the lint steps its call runs after the tiers against HEAD\" with wording that says the steps run after the tiers, `comments` from the merge base with the pair's parent branch inside a hub and from HEAD otherwise, and `pattern` and `tiers` against HEAD."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/run.go:218
    summary: "Every `--gate` call computes commentLintBase, reading the origin record and the merge base, even for a key with no comments lint, and can print the line that the comments lint reads only changes since HEAD for a step that never runs"
    fix: "In `internal/gatecli/run.go`, at both `runLints` call sites, compute the base only when `slices.Contains(cfg.Gates[request.gate].Lints, gateslot.LintComments)`, and pass \"\" otherwise. F1's new line for a key without the step needs the base too, so compute it once per call where either path needs it."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-body-verify-fix.md:41
    summary: "The shared webster verify-fix body tells the fixer that a fix left uncommitted when its time budget runs out is lost, but the fork fixer's prefix states no time budget"
    fix: "In `contracts/stencils/webster/webster-body-verify-fix.md` line 41, replace \"when your time budget runs out\" with \"when your turn ends or your time runs out\", so the reason holds for the fork fixer too."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/stencils/gatefix/gatefix-body-darn.md:32
    summary: "\"name it in your reply, with its test or file, and stop there\" reads as stopping all work, even when the wider gate still reports listed failures the fixer has not fixed"
    fix: "In `contracts/stencils/gatefix/gatefix-body-darn.md` line 32 and `contracts/stencils/webster/webster-body-verify-fix.md` line 44, replace \"and stop there\" with \"and do not chase it: fix only the listed failures, then write your reply\"."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatefixer/prompt_test.go:52
    summary: "TestRenderPrompt's new wanted string \"Your time budget is 25 minutes\" asserts the frame stencil's static prose along with the rendered value"
    fix: "In `internal/gatefixer/prompt_test.go` line 52, replace the wanted string \"Your time budget is 25 minutes\" with \"25 minutes\". Unverified: that the test still fails once `timeBudgetText` is broken, since no other wanted string holds \"25 minutes\"."
  - id: F9
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/loomshed/verifygate.go:295
    summary: "The board asks to name `lym loom lint-comments` with the gate's base in the writer prompts of gated rows; the diff names it only in the comment lint findings, so a writer sees it only after a rejection that already cost an attempt"
    fix: "Two choices for the run's parent: accept findings-only delivery as meeting the ask, as the change description's design decision argues; or add one line to the writer stencils of the Darn-Write and Code-Burler-Fix rows naming `lym loom lint-comments --base <merge base>` as the check before committing comments. The stencil files are unverified: this review did not read the writer stencils."
---

### [BLOCKING] A key without a comments lint still says nothing about comments

**Location:** `internal/gatecli/run.go:218`
**Issue:** The board entry asks that `lym gate test --gate <key>` lint comments from the base loom's verify gate uses, or print that it did not lint them.
The diff changes the base only inside `runLints`'s `comments` case, which runs only for a key whose `lints` list `comments`.
In this hub's `_bolt/_lym/config/gate.yaml`, `darn-write` and `code-burler-fix` declare no lints, and in `internal/gateslot/template.yaml` only `card` lists `comments`.
So `lym gate test --gate darn-write`, the call whose pass misled the cold fixer in issue #384, still lints no comments and prints nothing.
The fixer frame's new "Comment line findings" section helps, but the gate-key half of the ask stays unbuilt for the key the issue names.
The summary also says the call "linted comments only against HEAD", which does not hold for `darn-write`: that call linted no comments.

### [MEDIUM] The key's comments base is not the darn gate's base after a parent merge

**Location:** `internal/gatecli/failurereport.go#commentLintBase`
**Issue:** `commentLintBase` calls gatecli's `parentMergeBase` (`internal/gatecli/scope.go:1011`), the merge base with the local parent branch.
The darn gate's merge base is `taskMergeBase` (`internal/loomcli/subjects.go:120`), from the merge record's `MergedTip`, whose doc says the local parent branch can lag a tip the task merged.
With a lagging parent ref the key lints from an older commit, reports comment lines the parent's own commits brought in, and names a `--base` that differs from the gate's findings.

### [MEDIUM] Merge danger calls a config meaning change two-way

**Location:** `_lym/landing/summary.md`
**Issue:** A `comments` entry in a key's `lints` used to lint the working tree against HEAD, so a clean tree found nothing.
It now lints from the parent merge base, so a hub key such as the template's `card` fails on comments already committed on the branch.
The rubric marks a two-way call as a finding when the diff changes what a config setting means.

### [MEDIUM] template.yaml still says the lints run against HEAD

**Location:** `internal/gateslot/template.yaml:31`
**Issue:** The diff updated `internal/gatecli/doc.go` to say `comments` lints from the parent merge base, but the template's key comment, which hub operators read, still says every lint step runs against HEAD.

### [LOW] Every gated call reads the merge base for a lint it may not run

**Location:** `internal/gatecli/run.go:218`
**Issue:** `commentLintBase` is evaluated as an argument whatever the key's lints hold.
When the merge base cannot be read, a key with no comments step prints a line about a comments lint that never runs.

### [LOW] The fork fixer is told about a time budget it was never given

**Location:** `contracts/stencils/webster/webster-body-verify-fix.md:41`
**Issue:** The body is shared by the cold fixer, whose frame now states its budget, and the fork fixer, whose prefix states none.

### [LOW] "stop there" can halt a fixer before it fixes the listed failures

**Location:** `contracts/stencils/gatefix/gatefix-body-darn.md:32`
**Issue:** The line before says to fix what the wider gate still reports of the listed failures.
A wider run that reports both a listed failure and an unlisted one meets both rules, and "stop there" reads as stopping before the listed one is fixed.
The same wording is at `contracts/stencils/webster/webster-body-verify-fix.md:44`.

### [LOW] The time budget assertion pins stencil prose

**Location:** `internal/gatefixer/prompt_test.go:52`
**Issue:** The wanted string carries the frame's words "Your time budget is", so a rewording of the stencil fails the test with no behaviour change.

### [LOW] Writer prompts name the lint verb only in rejection findings

**Location:** `internal/loomshed/verifygate.go:295`
**Issue:** The board asks for `lym loom lint-comments` with the gate's base in the writer prompts of gated rows.
The diff puts it in the gate's comment lint findings, which reach the writer's re-prompt and the fixer's report, and changes no writer stencil.
Whether that meets the ask is the parent's call.

## Rejected

- The Loosened-Check trailer on `TestVerifyGate_RoundScenario` (the cause is no measurement): the removed assertion's behaviour, an untracked file kept out of the lint, no longer exists, and the new dirty assertion is stricter, so nothing was loosened.
- The `dirtyResult` text "ran no lint" at the two `verifytree.Verify` sites, where the lints already passed: reachable only when the tree changes between the gate's own dirty check and the run, and it misleads no fix.
- The darn form's tree-scoped empty command now fails a dirty tree where it passed before: this verdict change is what the doc's "holds the handoff until the worktree is clean" asks for.
- `timeBudgetText` rendering "not set" for a zero timeout that would stop the fixer at once: every caller's timeout setting is validated positive, so zero never reaches it.
- The Root-Cause trailer: it names the ordering defect the diff removes.
- G6 (not charging lint-only rejections): the board asks only to consider it, and the summary records the decline with its reason.
