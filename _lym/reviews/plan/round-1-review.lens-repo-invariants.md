```yaml
lens: repo-invariants
outcome: reported
```

**Per card — invariants checked, held or broken**

- Card 1: test seams held (`TestHubWorkspaceLayout` tier0 row table in existing core test package); doc text held (doc.go workspace section stays true); order held (keeps the `InstallWorkspaceContent` subtests until card 2).
- Card 2: test seams **broken** — `TestBuildWorkspaceFile` planned tier0 *parallel* while it stubs `LymBinary`, a package-wide variable (finding 1); doc text held (doc.go:493 sentence in targets; doc.go:490 stays true); order held.
- Card 3: test seams held (new fabriccli test tier1 sequential); order held (`RunsRootRelForTest` relies on existing `RunRecordPaths.RunsRootRel`, requiredseams.go:26).
- Card 4: test seams held (tier0 tables in fabriccore; its allowlist bars only non-stdlib imports and IO — `fabriccore/leaf_enforcement_test.go:18-27` — `filepath` already used there); doc text held (doc.go:679 mention in targets).
- Card 5: test seams held; doc text held (doc.go:209-238 Unwire/scratch link stay true); order held for its own gate (defers wiring entries to cards 8/9, which do not gate this card).
- Card 6: doc text held — doc.go:289 describes `PairTaskBranch` behaviour, unchanged; doc does not name the core rule as other moved verbs' sections do, but nothing becomes false. Order held.
- Card 7: held on all three.
- Card 8: doc text **broken** — `action.go`'s `ActionWorktreeAdd` comment (finding 2); `pattern/PATTERN-shed-driver.md:146` names a `shedrun` call `Add` no longer makes (finding 3). doc.go:248 rollback text in targets — held. Order held (uses cards 6, 7 before it).
- Card 9: doc text held (doc.go has no checkout section); order held.
- Card 10: held; edits `clone.go` after card 2's `lymWrittenInPrime` change, no conflict.
- Card 11: held; uses card 10's rules (before it) and existing action kinds from `fabriccore/reconcile.go`.
- Card 12: test seams held (tier1, installs nothing in-process); order held (its "tasks" member check needs card 2, before it).

**Findings**

1. **MEDIUM · consistency** — location: `_lym/plan/02-workspace-builder-seam.md` (`TestBuildWorkspaceFile`). The card plans `TestBuildWorkspaceFile` as "tier0, parallel" yet its rows need "the stubbed `LymBinary`'s path". `LymBinary` is a package-wide var; today's test of the same rows is deliberately not parallel for that reason (`internal/ideengine/workspacecontent_test.go:14`: "not parallel: it swaps the package's LymBinary seam"; lines 31-33 swap it). A parallel stub breaks D13's sequential rule for process-global seams and races with any other parallel reader of `LymBinary`. Fix: make the rows that stub `LymBinary` sequential (as `TestWorkspaceContent` is), or move them out of the parallel table.
2. **LOW · consistency** — location: `_lym/plan/08-add-flow.md` (Actions paragraph). Card 8 hands `ActionWorktreeAdd` a `SHA` (the parent's head), but the kind's comment says it reads "Store, Path and Ref" and the block says each kind "reads no other" (`internal/fabriccore/action.go:10`, `:54`). `action.go` is not among card 8's targets, so its comment becomes false. Fix: add `internal/fabriccore#ActionWorktreeAdd` (Extends) and amend its comment to name `SHA`.
3. **LOW · consistency** — location: `_lym/plan/08-add-flow.md` (the run-records seam). `pattern/PATTERN-shed-driver.md:146` says "`fabricengine.Add` drops the root `shedrun.RunsRootRel` names"; after card 8, `add.go` drops `internal/shedrun` and takes the root through `RunRecordPaths.RunsRootRel`. D7 asks every PATTERN background naming a moved symbol move with it in the same change, and no card lists this file. Fix: list `pattern/PATTERN-shed-driver.md` on card 8 and reword the line to say the root comes through fabric's run-records seam.

Tool calls:
1. grep fabric tests for reflective seam/closed-set tests and PATTERN.md/pattern/docs for changed symbols — manifest held no scan/test list.
2. Read PATTERN-shed-driver lines, doc.go passages, import allowlists naming vscode/shedrun/ideengine — needed the doc text the cards touch.
3. Read PATTERN-shed-driver.md 140-150 and doc.go 480-500 plus its checkout/rollback/unwire passages — needed the exact sentences to judge falsification.
4. Read RunRecordPaths, the LymBinary stubbing in workspacecontent_test.go and the vocabulary/token owner scans — to check card 3's order dependency and card 2's test seam.
5. grep owner sets naming the fabric packages — for the leaf/scan invariants.
6. Read the fabriccore/fabriclayout leaf import allowlists — to check card 4/7/9 `filepath` use against them.
