---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/stencils/pattern/pattern-directive-judge.md:13
    summary: "The judge and fixer directives now send the agent to `PATTERN.md` in its working directory, the anchor, so in a subfolder-anchored repository that still keeps PATTERN at its root they point at a file that does not exist; neither gets an inlined overview, so the root fallback the goal asks for does not reach them, and the relative `pattern/` pointer in every directive misses the root's background files the same way."
    fix: "In contracts/stencils/pattern/pattern-directive-judge.md:13 and contracts/stencils/pattern/pattern-directive-fixer.md:13, replace the bullet with `- The repository's rules are the entries of `PATTERN.md` in your working directory, or at the repository's root when your working directory holds none, each with a background file under pattern/ beside it.` Keep the text fixed, with no interpolated path, so the prompt prefix stays cache-stable. In the bullets that point at background files under pattern/ (pattern-directive-implementer.md:18 and the same bullet in the designer, orchestrator and review-fix stencils), add `beside the PATTERN.md you read` after `pattern/`. Then update the Design-decisions bullet in _lym/landing/summary.md that says the pointer does not reach the root copy."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/pairteardown/teardown.go:498
    summary: "When the sandbox clear fails, the refusal's way forward tells the operator to run `lym harden sandbox clear` in the git worktree root. The diff moved that clear to the pair's anchor because the strict cwd gate refuses the verb at the root of a subfolder-anchored worktree, so in that hub the named step cannot succeed."
    fix: "In internal/pairteardown/teardown.go, replace `worktree := fabricengine.WorktreePath(t.prime, req.Slug)` with `dir := fabricengine.WorktreePath(t.prime, req.Slug)` followed by `if pair, anchorErr := lymcwd.NamedWorktree(t.prime.HubPath, req.Slug); anchorErr == nil { dir = pair.AnchorPath() }`, and pass `dir` where the Errorf passes `worktree`. lymcwd is already imported (teardown.go:255). The file is at 968 lines, so the added lines stay under the 1000-line limit."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/pairteardown/sandboxclear_integration_test.go#TestClearWorktreeSandbox
    summary: "No test covers clearing the sandbox at a subfolder anchor, a case that broke before this change (the summary says the strict cwd gate refused the clear run from the root). Every row of TestClearWorktreeSandbox uses a root-anchored pair, so moving the lookup back to the worktree root would pass."
    fix: "Add an `anchorRel string` field to the table in TestClearWorktreeSandbox and a row `{name: \"RootAtASubfolderAnchorIsCleared\", binary: \"true\", withRoot: true, anchorRel: \"sub\", wantCleared: true}`. When anchorRel is set, write `anchorRel + \"\\n\"` to `filepath.Join(weftname.SiblingPath(prime.HubPath, slug), lymcwd.AnchorFileName)` (create the sibling directory first), and create the root at `filepath.Join(worktree, anchorRel, lymdirs.DotLymDirName, lymdirs.HardenSandboxDirName)` in place of the worktree root. weftname.SiblingPath is exported (internal/weftname/weftname.go:16) and lymcwd.AnchorFileName too (internal/lymcwd/anchor.go:32). Unverified: whether the stand-in binary can also assert its cwd. The row pins the lookup at the anchor, not the spawn's directory."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/geometry.go:27
    summary: "The Geometry.WorktreeRoot doc still calls the worktree root the directory holding PATTERN.md. The diff reads PATTERN.md at PaneCwd first (merriambase.go:77, render.go:233 and 461), so the root is only the fallback."
    fix: "In internal/websterengine/geometry.go:27, change the line to `// WorktreeRoot is the git worktree's root, the directory holding `.git` and go.mod, where PATTERN.md is read when PaneCwd holds none.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomshed/plancontext.go:85
    summary: "The planContextFindings doc still says the PATTERN findings read worktreeRoot's PATTERN.md. patternPlanFindings now reads pc.AnchorPath first (patternplan.go:46)."
    fix: "In internal/loomshed/plancontext.go:85, change `they read worktreeRoot's PATTERN.md.` to `they read PATTERN.md at pc.AnchorPath, and at worktreeRoot when the anchor holds none.`"
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hardenshed/doc.go:72
    summary: "The package doc still says SandboxRoot derives the sandbox root from the worktree root. The diff changed SandboxRoot to take the worktree's anchor (sandbox.go:22-25)."
    fix: "In internal/hardenshed/doc.go:72, change `SandboxRoot derives that root from the worktree root` to `SandboxRoot derives that root from the worktree's anchor`."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius `pattern` names less than the diff can break. The diff also changes where `lym harden sandbox` makes its root, which sandbox the fabric role guard admits a task session's verbs in, and where pair teardown runs the sandbox clear."
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** hub`. That one word covers the agents' PATTERN directives, the fabric role guard and pair teardown."
---

The diff does what the issue asks.
`PATTERN.md` and `pattern/` are read at the anchor first, then at the worktree root.
This holds for the working tree (`pattern.ReadOverview`), for reads from commits (`patternlint` over `TreeDirs`) and for the landing's overlap paths (`InTree`).
Every directive and lint caller passes an anchor it already holds.
The harden sandbox root moves to the anchor, and with it pair teardown's clear and the fabric role guard.
The fork lenses traced every change to a goal point, ran each new branch with boundary inputs, and found no error in the code.
What remains is the reach of the fallback into the stencils that point at PATTERN instead of inlining it, one refusal text, one test gap, and stale docs.

### [MEDIUM] Judge and fixer directives point only at the anchor's PATTERN.md

**Location:** contracts/stencils/pattern/pattern-directive-judge.md:13 (also pattern-directive-fixer.md:13 and the `pattern/` pointers in the other directive stencils)

**Issue:** Before this change, the judge and fixer were told that PATTERN.md lies at the repository's root, which is where every subfolder-anchored repository keeps it today.
They are now told it lies in their working directory, the anchor, and they get no inlined overview.
A repository that has not moved the file, the case the goal's fallback exists for, now sends both agents to a path that does not exist.
The judge then has no entries to weigh a finding's citation against.
The rubric's stencil-wording rule applies: the stencil weakens a pointer that the answer key asked to extend, not to drop.
The summary names the gap as a design decision, but the goal asks that such a repository keep working until it moves.

### [MEDIUM] Teardown's clear-failure way forward names the worktree root

**Location:** internal/pairteardown/teardown.go:498

**Issue:** `clearWorktreeSandbox` now runs at the pair's anchor, read through `lymcwd.NamedWorktree` (sandboxclear.go:22-36).
The refusal it returns on failure still tells the operator to run the clear in `fabricengine.WorktreePath(...)`.
In a subfolder-anchored worktree the strict cwd gate refuses the verb there, as the summary's sweep section states.

### [MEDIUM] No test covers the sandbox clear at a subfolder anchor

**Location:** internal/pairteardown/sandboxclear_integration_test.go#TestClearWorktreeSandbox

**Issue:** The summary says that, before this change, teardown could not clear a sandbox in a subfolder-anchored hub.
No test covers the fix.
Every row of `TestClearWorktreeSandbox` builds the root at the worktree root with no recorded anchor, where anchor and root coincide.
A regression back to `fabricengine.WorktreePath` would pass all of them.

### [LOW] webster Geometry.WorktreeRoot doc still holds PATTERN.md at the root

**Location:** internal/websterengine/geometry.go:27

**Issue:** The doc comment describes the pre-change layout, and the diff's own callers in this package now read the anchor first.

### [LOW] planContextFindings doc names only worktreeRoot's PATTERN.md

**Location:** internal/loomshed/plancontext.go:85

**Issue:** The doc comment was not updated when `patternPlanFindings` began reading `pc.AnchorPath` first.

### [LOW] hardenshed package doc derives the sandbox root from the worktree root

**Location:** internal/hardenshed/doc.go:72

**Issue:** The package doc contradicts `SandboxRoot`'s new parameter and its updated doc comment.

### [LOW] Blast radius names only pattern

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The change description's own sweep section names the role guard, the harden verbs and pair teardown as changed.
A fault in the role guard's new walk could wrongly refuse or admit fabric verbs for task sessions, which `pattern` does not cover.
The `two-way` door holds: the diff changes no record format another binary reads, no config meaning, deletes no data and pushes nothing.

## Rejected

- `.dev-bin` stays at the worktree root (hardencli/cli.go:265): it is this repository's own development build, tied to the module at the root, and the summary names it as checked and left alone. It is no file lym keeps for a worktree.
- The `Loosened-Check: TestPlanTable` trailer: the flipped row asserts the new behaviour the goal asks for, and the trailer names it with its cause; nothing was loosened beyond that.
- `patternlint`'s `overviewPath` and `check.go`'s `overviewFileName` repeat `PATTERN.md` beside `pattern.patternFileName`: the repetition was there before the review base, and the diff only rewords a comment.
