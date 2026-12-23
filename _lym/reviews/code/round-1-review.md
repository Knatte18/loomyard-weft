---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccli/roleguard.go:388
    summary: "The coordinator text tells the coordinator to run `lym fabric merge-in`, but the coordinator is a sampler session and the role guard refuses it that verb, with merge-stage, merge --continue and merge --abort."
    fix: "In `sandboxedRoleRefusal`, widen the condition `darnengine.IsMergeTaskWriter(name) && mergeTaskVerb(cmd)` to `(darnengine.IsMergeTaskWriter(name) || agentname.MatchesRole(name.Role, samplerengine.Role)) && mergeTaskVerb(cmd)`, and import `internal/samplerengine`; `go list -deps` shows fabriccli already links it and it does not import fabriccli. Update the three comments that name the merge verbs' users (the file header, `mergeTaskVerb`, `sandboxedRoleRefusal`) to name a sampler session too. In `internal/fabriccli/roleguard_test.go`, add the strand `ly:rewrite:sampler` to the existing list of admitted strands at line 259, and add no new test. Apply F4 first: it frees 22 changed lines, and the whole change must stay at or below 1,500 changed lines (it stands at 1,499). Then set the figures in the `## Size` section of `_lym/landing/summary.md` from `git diff --numstat`, and name the widened guard in the description."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:308
    summary: "The tree-sitter rule allows the link only to packages that call the code index for real, and the diff adds two packages that link the grammars without calling the index."
    fix: "Change the bullet to: `Linking tree-sitter slows a test binary's link, so only the packages that call the code index for real, or read source by its grammar, may do it.` The code stays as it is, since the task asks for the grammars."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:51
    summary: "The merge-in step cannot run as written: the verb needs a branch argument, and it refuses a worktree with tracked uncommitted changes, which is the normal state while up to 6 leads run."
    fix: "Replace the line with: `Between areas, when no lead runs and every finished area is committed, take the parent branch in with `lym fabric merge-in <parent branch>`; it refuses a worktree with uncommitted changes.` Keep it to one or two lines for the size cap."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:38
    summary: "The change edits the allowed list of `TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt`, a tier1 test no passing verify call ran, and the change description does not say it was not run."
    fix: "Add to `## Tests`: `TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt` in `cmd/lym`, whose allowed list gains the two new packages, was not run; run it with `lym gate test --tier 1 ./cmd/lym -- -run '^(TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt)$'`. If you run it and it passes, say that instead."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/hubview/run_test.go:340
    summary: "The retry loop for the dev server's port changes a test of another module that no point of the task asks for and no other change forces; it takes 22 of the 1,500 allowed lines."
    fix: "Restore `internal/hubview/run_test.go` to its text at d5b66a9d1b44071740e2f7deb83e73a9fc180621 in a new commit, remove the bullet on `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` from the `## Tests` section of `_lym/landing/summary.md`, and correct its `## Size` figures. State in the fixer report that the port race remains, with the measured case from commit 088fafe66 (port 40257 after 43333 was freed), so that it can be filed as a note."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:39
    summary: "The lead's output path fails in two cases: `lym shuttle run` refuses an output file that exists, so step 3's second run of an area is refused, and it resolves a relative path from the worktree root, while `.scratch` lies at the anchor."
    fix: "Change the flag to `--output-file \"$PWD/.scratch/rewrite/<area>.md\"`, since the coordinator's shell stands at the anchor, and end step 3 with `With many, remove the lead's report and run the area again.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:56
    summary: "`lym gate test` with no flag runs tier0 over the diff from the parent merge base, not over the whole tree as the text says."
    fix: "Change the sentence's opening to: `Run `lym gate test`, which covers what the branch changed, and settle what it shows;`. Name no tier, since the tiers differ per hub."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/rewriteengine/comments.go:30
    summary: "The pattern for the JavaScript and C# tool directives is not anchored and takes any comment that opens with the word eslint, so rewriting `// eslint is run by CI.` or a comment holding `https://eslint.org` fails the check as changed code."
    fix: "Change line 30 to open with `|^(//|/\\*)\\s*(eslint-|` in place of `|(//|/\\*)\\s*(eslint|`, and add the alternative `|^/\\*\\s*eslint\\s` for a rule configuration comment. Leave line 29 unanchored, since a `# noqa` may follow other text in one comment. The edit changes lines the diff already adds, so it costs no size."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/rewriteengine/comments.go:82
    summary: "In a Go example test, `// Output:` counts as code but the expected lines below it do not, so a worker can change the expected output and the check passes."
    fix: "In `readGo`, keep a bool that is set when a comment matches `^// (Unordered )?[Oo]utput:` and cleared by any token that is no comment, and write a comment to `code` while it is set. If the change adds no more than about 5 lines it fits the size cap once F4 is applied. To cover it, add one replacement to the Go row of `TestCommentsOnlyTellsCommentsFromCode`, and no new test."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:33
    summary: "The list of caches a run keeps under `.lym` lacks the new `rewrite/<round>.json` plans."
    fix: "Add `the round plans of a rewrite, `rewrite/<round>.json`,` to the list, on a line before `the hub's session history of finished agent sessions,`."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/rewritecli/cli.go:66
    summary: "The help of `lym rewrite new` says it runs anywhere in the hub, but `lymcwd.Resolve` refuses every directory that is not a worktree's anchor."
    fix: "Replace `It runs anywhere in the hub.` with `Run it from the anchor of any worktree of the hub.`"
---

The commands do what the task asks, and the diff is within its size and test limits.
What stops approval is the coordinator text: one step it gives is refused to the session that reads it.

I ran 25 text pairs through `CommentsOnly` from a scratch program, over all five languages.
Ordinary comment and docstring additions passed in each language, and commented-out code and changed string values were caught.
F8 and F9 come from that run too.
Recent transcripts on this machine record `effort`, full model ids that hold the alias, Haiku's included, and `scribe:<name>` skill inputs, so the worker check compares like with like.
I ran no gate and no `lym rewrite` verb.

### [BLOCKING] The coordinator may not run the merge it is told to run

**Location:** `internal/fabriccli/roleguard.go:388`, reached from `contracts/specs/rewrite-coordinator-spec.md:51`

**Issue:** The task that `lym rewrite new` files runs on the sampler recipe, so its coordinator's role is `sampler`.
`sandboxedRoleRefusal` lets the merge verbs through only for the driver, an orch and the darn writer of a merge task.
Any other session gets a refusal that tells it to "stop and report status: FAILED".
`PATTERN-refusal-way-forward` says no spec names a step that agents' settings deny.
The task asks for the ordinary `lym fabric merge-in`, so the guard is what has to give.
I read the guard and did not run the verb from a sampler session.

### [BLOCKING] The tree-sitter rule forbids the link the change adds

**Location:** `pattern/PATTERN-test-speed.md:308`

**Issue:** The rule says "only the packages that call the code index for real may do it".
`internal/rewriteengine` links the grammars directly, and no commit carries a departure for it.
The task requires the grammars, so only the rule's sentence is wrong.
It is BLOCKING because this round's rules make every broken constraint so; the repair is one sentence.

### [MEDIUM] The merge-in step lacks its branch and its precondition

**Location:** `contracts/specs/rewrite-coordinator-spec.md:51`

**Issue:** `merge-in` takes exactly one argument, and the text gives none.
Its guard also refuses a code checkout with tracked uncommitted paths (`pairDirtyReasonThrough` in `internal/fabricengine/mergeguards.go`).
With several leads at work the worktree holds their edits, so the merge works only when no lead runs and all areas are committed.

### [MEDIUM] A changed test that was not run is not named

**Location:** `_lym/landing/summary.md:38`

**Issue:** The diff adds two entries to the allowed list of `TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt`.
The verify calls did not run that test, and the description does not say so.

### [LOW] A test of another module is changed

**Location:** `internal/hubview/run_test.go:340`

**Issue:** Nothing in the task concerns the hub view, and no other change touches it.
The loosening itself is sound: its trailer names a measured case, and the test still fails when no server keeps its predecessor's port.
It belongs in a change of its own, and its 22 lines are needed for F1.

### [LOW] The lead's output path fails on a second run and under a subdirectory anchor

**Location:** `contracts/specs/rewrite-coordinator-spec.md:39`

**Issue:** `Spec.validate` in `internal/shuttleengine/spec.go` refuses an output file that exists, and the text gives a repeated area the same path.
It also joins a relative path onto the worktree root.
In a worktree anchored below its root, the report then lands in a new `.scratch` directory at the root of the code repository.

### [LOW] The closing gate call does not cover the whole tree

**Location:** `contracts/specs/rewrite-coordinator-spec.md:56`

**Issue:** The help of `lym gate test` gives tier0 as the default tier and the diff from the parent merge base as the default scope.
The text promises the whole tree.

### [LOW] Prose about eslint reads as a directive

**Location:** `internal/rewriteengine/comments.go:30`

**Issue:** The alternative matches `eslint` with nothing after it, anywhere in the comment where `//` or `/*` precedes it.
In my run, a rewrite of `// eslint is run by CI.` was judged as changed code.
The URL case follows from the missing anchor; I did not run it.

### [LOW] The expected output of a Go example passes as a comment

**Location:** `internal/rewriteengine/comments.go:82`

**Issue:** Each comment line is a token of its own, and only the `// Output:` line matches the pattern.
In my run, changing `// hello` to `// goodbye` below it passed as comments only.
The gate at the end would catch the failing example, hence LOW.

### [LOW] The cache list lacks the rewrite plans

**Location:** `pattern/PATTERN-lym-files.md:33`

**Issue:** The bullet lists what a run keeps under `.lym`, and `PlanPath` adds a file the list does not name.

### [NIT] The help of `new` promises more places than it runs from

**Location:** `internal/rewritecli/cli.go:66`

**Issue:** `locate` calls `lymcwd.Resolve`, which refuses the hub directory and any directory above or below an anchor.

## Rejected

- Test functions without docstrings put Python, C#, TypeScript and Rust test files in the `long` round (code-correctness F4): no verdict is wrong, and the skills each worker loads say a test function has none. The cost is extra blocks.
- A trailing comment on the line above counts as a docstring (code-correctness F5): it matters only when such a declaration is a file's sole gap, and the task puts rare cases out of scope.
- cgo preambles that open with neither `#cgo` nor `#include` (part of code-correctness F1): a rare case, out of scope by the task.
- Anchoring the `#` directives (part of code-correctness F2): a `# noqa` can follow other text in the same comment, so an anchor would let real directives pass as prose.
- The wait without a deadline in the hub view test (code-correctness F6): F4 removes the code.
- NotebookEdit and MultiEdit are not classed as file edits (code-affected-set F4): no language row takes notebooks, and the worker's prompt names the file-edit tool.
- A rewritten Python attribute docstring, a string below an assignment, reads as changed code (handler): seen in my run, but it is no docstring of a module, class or function, and the task puts rare cases out of scope.
