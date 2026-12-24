---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/nocode.go:20
    summary: "In a repository with no code, a Go --card call whose card names a package that was never written passes with nothing run, although the entry keeps a named target that matches nothing red"
    fix: "In `withoutCode` in internal/gatecli/nocode.go, also return sc unchanged when `sc.form == scopeCard && len(sc.modules) > 0`. A card that names no Go source has no modules, so it still runs nothing. Say in the function's doc comment that a card scope that names packages is returned as it is, and add the case to the sentence of the section `A repository with no code` in internal/gatecli/doc.go that opens `Explicit targets, a key of scope`. Extend the existing no-code step of TestGateTest_ScopeFlows in internal/gatecli/scopes_integration_test.go: under the go scoper, before lib/lib.go is written again, call `--gate card --card 1` and assert that tier0's command runs over the packages card 1 names. The rig's card 1 targets lib/lib.go and nested/n.go, and the step has removed nested/go.mod, so the expected targets are probably ./lib and ./nested in one call; that list is unverified."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/doc.go:355
    summary: "The declared bounds of the no-code check leave out the cases where existing tests are skipped and the tier passes"
    fix: "In the section `A repository with no code` of internal/gatecli/doc.go, add bounds for the cases where the tier passes although its runner would have found code: code only in ignored files or in a git submodule, which the listings do not show; code only under a directory named like one of the row's fixture or tool directories, such as src/coverage in TypeScript or crates/target in Rust; and a tier whose command takes targets but runs another language's tests than the hub's row. Change no code for these."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/run.go:643
    summary: "A tier skipped for want of code also prints that the scope is empty, which names a second and wrong cause under a key of scope all"
    fix: "Add a field `noCode bool` with a doc comment to `tierRun` in internal/gatecli/tiers.go, and set it from `share.noCode` where `planTierRuns` builds the run. In `runListed` in internal/gatecli/run.go, print the line `the scope is empty, so ... runs no command` only when `run.noCode` is false, and keep the rest of that branch."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:234
    summary: "Docs still say a carry: false tier runs whole under every scope form but explicit targets, and that a shared_build tier with no invocation runs the build; neither holds in a repository with no code"
    fix: "In docs/dotnet-hub.md, replace `Three paths still skip or narrow` with wording that gives no count, and add a repository that holds no code yet, for a tier whose command takes targets, to the list after it. In internal/gatecli/doc.go, extend the sentence of the section `A repository with no code` that opens `A tier whose command takes targets then runs no command` to say that this includes a tier with `carry: false`, and add `bar in a repository with no code` to the sentence at line 267 on `carry: false` and to the one at line 385 on a `shared_build` tier with no invocation."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/langtable/literalscan_enforcement_test.go#rowLiterals
    summary: "The new row fact runner_extensions is outside the scan that keeps a row's file-name facts out of other code, while the rule covers every file-name fact"
    fix: "In `rowLiterals`, append `row.Files.RunnerExtensions...` and name the runner extensions in its doc comment. Add an entry for internal/hubview/server.go to `literalExemptions`, with the reason that its .js is the content type key of a static file. In pattern/PATTERN-language-table.md, under Literals, add the runner extension to the list of what the tier0 scan matches. A grep of internal, cmd and lymnet for the shipped runner extensions as whole double-quoted literals found only that file and internal/typescriptimpact/resolve.go, which is already exempt."
  - id: F6
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/nocode.go:37
    summary: "A comment inside lacksCode explains the order of the listings by how another package of the repository behaves, which the comment rules forbid"
    fix: "Replace the comment above the loop in `lacksCode` with a reason that names no other code's behaviour, such as `The tracked files alone settle nearly every repository, so the untracked ones are listed second.`"
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/rig_test.go:534
    summary: "The new step commits to the prime with a git merge and sets primeChanged by hand, while reset's doc says a step changes the prime only through commitOnPrime and editPrime"
    fix: "Change the last sentence of the doc comment of `reset` in internal/gatecli/rig_test.go to say that a step that changes the prime sets primeChanged, which commitOnPrime and editPrime do themselves."
---

The diff makes the change the entry asks for, and nothing here blocks it.
The two tier1 flows the diff touches, `TestGateTest_ScopeFlows` and `TestGateTest_LiveFlowsOverOneHub`, passed under `lym gate test`,
and so did tier0 of `internal/gatecli` and `internal/langtable`.

What the focus asked, and what I settled:

- **Removal of the last package.**
  A staged, unstaged or committed removal still runs the tiers wherever the call has a base or a parent branch:
  the index still lists an unstaged removal, and the starting commit holds a staged or committed one.
  After a merge from the parent, the merge base is the parent's merged tip, which still holds the code.
  A renamed last file is still a code file.
  Only a removal already committed in a worktree with no parent branch passes, and `doc.go` declares that bound.
- **Finalize's narrowed call.**
  `--tier0-base` derives its set before the no-code check.
  In a module with no package the derivation gives an empty set or falls back to whole, and the check handles both.
- **Readers of the empty pass.**
  A run with no invocation writes no green entry, so no later tier is carried on it.
  `verifytree` records a pass per command and tree, so a tree that gains code runs again.
- **Tests.**
  The new step covers the starting commit, the untracked file and the named target.
  The Go file added to the carry flow keeps that flow testing the carry.
- **The Go default for `gate.inert_paths`.**
  The entry asks only to consider it, and the change description gives the reason for leaving it out.

### [MEDIUM] A card that names an unwritten package passes in a repository with no code

**Location:** `internal/gatecli/nocode.go:20`
**Issue:** `withoutCode` exempts explicit targets and scope `marked`, but not a `--card` scope.
`planparser.CardPackages` keeps a directory a card writes Go source to even when it is missing on disk, so `sc.modules` holds `./lib`.
`scopeInvocations` returns nothing at its `sc.noCode` case, before it reads those modules.
So in a repository that holds only a `go.mod`, the card gate of a card whose implementer wrote nothing now passes.
Before the diff the tier's command ran over `./lib`.
The entry says the gate stays red "when a named target matches nothing".
Two lenses found this independently: code-correctness as its F1 and code-scope as its S1.
I traced it in the code and did not run it.

### [LOW] The declared bounds leave out the cases that pass without running tests

**Location:** `internal/gatecli/doc.go:355`
**Issue:** The two bounds in the section cover a tier that still runs and a removal that is not seen.
The file check also differs from the runner in the other direction, where existing tests are skipped and the tier passes:
ignored files, a submodule, a source directory named like a tool directory, and a tier of another language than the hub's row.
Each needs a repository with no other code of the row's language, so I ask for the bounds and not for a code change.
This merges F2, F3 and F4 of the code-correctness lens, and I added the ignored files.

### [LOW] A tier with no code prints two causes

**Location:** `internal/gatecli/run.go:643`
**Issue:** `planTierRuns` prints that the repository holds no code.
The run then reaches `runListed` with no invocation, which prints that the scope is empty.
Under a key of scope `all` the scope is whole, and an empty scope is what a change of inert files gives.

### [LOW] Docs on `carry: false` and `shared_build` miss the new exception

**Location:** `docs/dotnet-hub.md:234`
**Issue:** The `sc.noCode` case comes before the `carry: false` case in `scopeInvocations`, and a new row of `TestPlanTierRuns` pins that.
`docs/dotnet-hub.md` still counts three paths that skip such a tier.
`internal/gatecli/doc.go` says at line 267 that the tier runs whole under every scope form but explicit targets,
and at line 385 that a `shared_build` tier with no invocation runs the build.

### [LOW] The literal scan does not read the new row fact

**Location:** `internal/langtable/literalscan_enforcement_test.go#rowLiterals`
**Issue:** `PATTERN-language-table` says a row's file-name facts are spelled only in the table and in the code behind its kinds.
`rowLiterals` says it returns every such fact, but it leaves out `RunnerExtensions`.
No code breaks the rule today, so this is a gap in the guard and no violation of the entry.

### [NIT] A comment describes another package's behaviour

**Location:** `internal/gatecli/nocode.go:37`
**Issue:** The comment says the tracked listing "starts no git process", which is how `internal/gitrepo` works inside.
`scribe:code-quality` says a comment never says how another package in the repository behaves.

### [NIT] The rig's doc no longer matches the new step

**Location:** `internal/gatecli/rig_test.go:534`
**Issue:** The new step sets `f.primeChanged` itself and merges into the prime with git.
The doc of `reset` says a step changes the prime only through `commitOnPrime` and `editPrime`.

## Rejected

- No lens finding was rejected outright.
  S1 of code-scope is the same defect as F1 of code-correctness.
  F2, F3 and F4 of code-correctness are kept as one finding on the declared bounds.

## Focus departures

- "run each runner's empty-repository case against the diff's claim, the Python one included":
  I ran none of them.
  The shell guard refuses a raw Go test run and the Python interpreter here, and no build may stand under `.scratch`,
  the one place scratch files may go.
  The claim that the pytest, vitest and cargo-nextest presets fail on an empty repository therefore rests on the runners' documented behaviour,
  as the change description says itself.
  The no-code check does not depend on it: it skips the command before any runner starts.
