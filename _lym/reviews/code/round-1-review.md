---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/unusedimports/step_integration_test.go#TestStepRun
    summary: TestStepRun fills Step.Build with a hand-written stand-in for gatecli.BuildWorktree, the module that fills the seam in production, against PATTERN-test-stand-ins
    fix: "In internal/unusedimports/step_integration_test.go, drive the real build. Build the fixture inside a hub from hubforge.CopyHub(t, hubforge.Shape{Anchor: \".\"}) (as internal/gatecli/worktreebuild_integration_test.go does): write the C# files under h.PrimeWorktree(), commit the base and the branch commit there with gitkit, and set Step.Root to h.PrimeWorktree(). Set Step.Build to a wrapper that counts its calls and passes each one to gatecli.BuildWorktree(ctx, h.Location, cfg, \"test build\", out), which PATTERN-test-stand-ins admits as a counting wrapper over the real module. cfg is a gateslot.Config{Slots: 1, Build: gateslot.BuildStep{Command: ..., TimeoutMin: 1}}: for the kept row a command that passes, and for the put-back row one that rewrites Lib/Old.cs and exits 1, such as printf '// touched by the build\\n' > Lib/Old.cs; exit 1. Assert the put-back note against BuildWorktree's own error text, gate.build exited 1. For the no-build row, keep Build nil. Unverified: that the prime worktree of a copied hub stays clean for verifytree.DirtyPaths once the fixture commits land, which I did not read in hubforge. gatecli does not import unusedimports, by the importer grep, so the test import makes no cycle."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gateslot/keynames.go#buildKey
    summary: The diff declares buildKey = "build" in gateslot while gatecli keeps its own buildKey = "build", so the key name is declared twice, against PATTERN-code-conventions' one named constant
    fix: "In internal/gateslot/keynames.go, rename the new unexported buildKey to the exported BuildKey and update its uses in gateslot (keynames.go BuildKeyName and the config.go category map). In internal/gatecli/keynames.go, change buildKey = \"build\" to buildKey = gateslot.BuildKey, as the same const block already aliases scoperKey = gateslot.ScoperKey and gatesKey = gateslot.GatesKey."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/unusedimports/remover.go:39
    summary: The diff declares dotnetProgram = "dotnet" a second time beside sourceformat's own dotnetProgram, against PATTERN-code-conventions' one named constant declared once
    fix: "In internal/sourceformat/format.go, rename dotnetProgram to the exported DotnetProgram and update its uses in that package. In internal/unusedimports/remover.go, delete the local dotnetProgram constant and use sourceformat.DotnetProgram, adding the sourceformat import to that file; the package already imports sourceformat in step.go, so no new dependency arises."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/unusedimports/remover.go:74
    summary: The board entry asks for dotnet format style --diagnostics IDE0005 --severity info --include <files>; the diff runs --severity hidden and adds a project argument, and the record has no entry licensing either
    fix: "Leave the code in place and defer this finding to the run's parent. The parent rules whether --severity hidden and the project argument stand: the writer's reason, in the change description and docs/dotnet-hub.md, is that under info the command exits 0 and removes nothing, since IDE0005's default severity is hidden, and that a worktree root can hold no project or several. Or the parent asks for info as the entry names it."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/unusedimports/doc.go:11
    summary: The package doc says the step leaves the worktree as it found it when it commits nothing, but putBack leaves an untracked, non-ignored path the remover or the build made, which keeps the tree dirty for the format step and the next gate
    fix: "In internal/unusedimports/doc.go, replace the sentence about leaving the worktree as it found it with a bound. It should say that the step puts back every tracked file it or the build changed, and leaves an untracked path that git does not ignore, such as a build output, which dirties the tree for the formatting and the next gate. The method doc of Step.Run already says such a path is left and logged."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/unusedimports/step.go#Step.Run
    summary: When the build passed but putBack(repo, removed) fails, Run returns at once and leaves the removal uncommitted beside the files it failed to restore, a partial edit the focus asks the restore path never to leave
    fix: "In internal/unusedimports/step.go Step.Run, when s.putBack(repo, removed) returns an error, also call s.putBack(repo, nil) so the removed files go back too, and return errors.Join of both errors, so the step ends with no partial edit wherever a write succeeds."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names loom, but the diff also changes the gate config load (gateslot's struct, keys and categories), which every lym gate test call reads, and the build path of lym gate red-first"
    fix: "In _lym/landing/summary.md, change the line **Blast radius:** loom to **Blast radius:** gate."
---

### [BLOCKING] The import step's test fakes the hub build that gatecli supplies

**Location:** `internal/unusedimports/step_integration_test.go#TestStepRun`

**Issue:** In production, `Step.Build` is filled by `loomcli`'s `formatStepOf` with a closure over `gatecli.BuildWorktree`, which belongs to another module.
The test replaces it with a function that it wrote itself.
That function makes up the build's error text (`errors.New("gate.build exited 1")`) and acts out a build's side effect by writing `Lib/Old.cs`.
PATTERN-test-stand-ins says a fake of a seam that another module fills simulates that module, and that no change adds such a stand-in.
`gatecli.BuildWorktree` can be driven in a test, as `internal/gatecli/worktreebuild_integration_test.go` does over a `hubforge` hub, so the test can use the real module.

### [BLOCKING] The gate build key is declared in two packages

**Location:** `internal/gateslot/keynames.go#buildKey`

**Issue:** The diff adds `const buildKey = "build"` and `BuildKeyName()` to gateslot.
`internal/gatecli/keynames.go:23` keeps its own `buildKey = "build"`, and `BuildWorktree` renders its errors from that one.
The same key name is now two constants.
PATTERN-code-conventions asks for one named constant, declared once and referenced everywhere.

### [BLOCKING] The .NET program name is declared twice

**Location:** `internal/unusedimports/remover.go:39`

**Issue:** `remover.go` declares `const dotnetProgram = "dotnet"`, and `internal/sourceformat/format.go:237` already declares the same constant.
These two are the only declarations of the name in non-test Go.
PATTERN-code-conventions asks for one named constant, declared once.

### [MEDIUM] The command departs from the one the board entry names

**Location:** `internal/unusedimports/remover.go:74`

**Issue:** Goal item 3 names `dotnet format style --diagnostics IDE0005 --severity info --include <files>`.
The diff runs `dotnet format style <project> --diagnostics IDE0005 --severity hidden --include <files>`.
The writer's reason is sound: IDE0005 is hidden by default, so `info` would remove nothing, and the tool needs a project when the root holds none or several.
Still, it is a change to what the entry asks for, and only the parent can rule on it.
A revert to `info` would leave the step removing nothing, so the code stays as it is while the parent decides.

### [LOW] The package doc claims more than the put-back does

**Location:** `internal/unusedimports/doc.go:11`

**Issue:** `putBack` only logs a path that HEAD does not hold.
An untracked output that is not ignored therefore stays, and `verifytree.DirtyPaths` counts it.
The formatting that follows then skips the dirty tree, and the next verify gate refuses it.
The method doc of `Step.Run` states this, but the package doc says the step leaves the tree as it found it.
A hub whose builds leave unignored outputs would already dirty its gate runs, so a stated bound is enough here.

### [LOW] A failed put-back on the success path leaves a partial edit

**Location:** `internal/unusedimports/step.go#Step.Run`

**Issue:** After a passing build, `putBack(repo, removed)` restores the other files the tool or the build touched.
When it fails, `Run` returns before both the commit and any put-back of the removal.
The worktree is then left holding an uncommitted removal and some files only partly restored.

### [LOW] The blast radius is narrower than what the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The change description puts the blast radius at `loom`.
The diff also changes `gateslot.Config` decoding and its `ConfigSpec` categories, which every gate call loads.
It also reroutes the build of `lym gate red-first` through the new `worktreeBuild`.
If either is wrong, `lym gate` breaks outside any loom run.

## Rejected

- code-correctness finding 3: it asks to cache a removal that failed to build, so that later rows skip it. Each later arrival follows a row that wrote code, so the tree differs and a cache keyed on the tree would rarely hit. The build that repeats is the safety check the entry asks for, so this is a cost trade-off, not a defect.
- `TestSwitchedByGateConfig`'s fake `removeImports` and `format` (handler check): both seams are filled in production by closures that `loomcli`'s own `formatStepOf` builds. PATTERN-test-stand-ins treats such a seam as no stand-in.
- The `two-way` door (handler check): the diff adds config keys with a default but reinterprets no setting. The formatted-trees record keeps its format, and the formatting commits were pushed before this change too.
