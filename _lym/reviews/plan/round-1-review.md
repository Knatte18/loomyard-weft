---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/plan/03-scans-take-module-owners.md:213
    summary: "Cards 3, 2, 22 and 23 spell the module's directory and path as repeated literals beside the `scankit.NetworkModuleDir` and `scankit.NetworkModulePath` constants card 3 declares, which breaks PATTERN-code-conventions (a name or path that can go stale is one named constant, declared once and referenced everywhere)."
    fix: "In card 3, declare `moduleTempDir` as `scankit.NetworkModuleDir + \"/internal/tempdir/\"` and `moduleLinkDir` as `scankit.NetworkModuleDir + \"/internal/links/\"` in place of the `lymnet/...` literals; `cmd/lym/baretemp_test.go` and `internal/fslink/linkcalls_enforcement_test.go` (package `fslink_test`) both import scankit already. In card 2's Intent, state that `networkModuleFailures` compares the module path with `scankit.NetworkModulePath` and the replace target with `\"./\" + scankit.NetworkModuleDir`, never with a literal. In card 22, state that each owner directory in the table is built from `scankit.NetworkModuleDir`, and in card 23, that `repositoryDirectory` maps through `scankit.NetworkModulePath` and `scankit.NetworkModuleDir`. No target changes."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md#farmkit-imports-the-module-kit
    summary: "The shared decision `farmkit-imports-the-module-kit`, carried by cards 14 and 21, lets `internal/testkit/farmkit/peers.go`, a non-test lym file, import the module's test support. D5 of the decision record says lym's tests may import it and no non-test lym file does, and no Added after Discussion entry records the exemption."
    fix: "Offer the parent two choices. Either record an Added after Discussion entry that accepts `internal/testkit/farmkit` as a temporary exemption from D5's no-non-test-importer rule until `lymnet-farm-layer` moves the kit, which keeps cards 14 and 21 as written. Or keep D5 as written, and have card 14 move or rewrite the release-dependent half of `internal/testkit/farmkit/peers.go` so that no non-test lym file imports `lymnet/testkit/netkit`, dropping the exemption constant from card 21."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/21-scans-walk-the-module.md:1197
    summary: "D7 has every repository-wide scan apply D4's counterparts as owners, but card 21's search (`Roots:|ScanRoots|LengthRoots`) finds only rooted scans. The whole-tree walks with no Roots already enter `lymnet/` (`internal/testkit/scankit/scankit.go:267-269`), and their failure lines still name lym owners a module file cannot import: `cmd/lym/tolerantrecords_test.go:40` names `internal/state`, and `cmd/lym/tierpurity_test.go:202,218` name `tiergate.Require`."
    fix: "Widen card 21's Intent with a second search, `grep -rn 'scankit.Walk(t, scankit.Options{' --include=*_test.go internal cmd tools | grep -v 'Roots:'`, that enumerates the walks with no Roots. For each walk whose failure line names a lym owner, have the line name the module's counterpart for a file under `scankit.NetworkModuleDir`: `records` in place of `internal/state` in `cmd/lym#TestTolerantRecords_NoStrictJSONDecode`, and `tiercheck.Require` in place of `tiergate.Require` in the two lines of `cmd/lym#tierPurityFailures`. Add those members under the card's Edit, unverified against the plan gate because the overlay run did not cover this fix. Name the other walks it finds as walks whose rule a module file cannot break, or whose lines need no counterpart."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/01-module-and-tier-check.md:145
    summary: "Card 1 lets a test opening with `tiercheck.Require` pass the tier readers, but no card updates the comments saying every test opens with `tiergate.Require`. Those are the `RequireImportPath` doc at `internal/impactset/guards.go:31` and the docs of `TestTierTags_OneTierPerTestFile` (`cmd/lym/tiertags_test.go:17`) and `TestTierPurity_UntaggedTestsSpawnNothing` (`cmd/lym/tierpurity_test.go:100-102`)."
    fix: "Add `internal/impactset#RequireImportPath`, `cmd/lym#TestTierTags_OneTierPerTestFile` and `cmd/lym#TestTierPurity_UntaggedTestsSpawnNothing` under card 1's Edit, and say in its Intent that their comments name `tiercheck.Require` as the network module's form. `validate-plan --overlay` passes with these three targets. The file headers of the two test files (`cmd/lym/tiertags_test.go:1-2`, `cmd/lym/tierpurity_test.go:2`) cannot be targeted as file paths, since the `edit-test-file` check refuses a test file under Edit; leave them as they are."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/11-state-handed-in.md:3
    summary: "Card 11 creates the lym package `internal/netstate` with no `doc.go`, and no card adds its line to the package tree in `docs/overview.md`, which cards 10, 13, 14 and 15 keep current for the packages they touch."
    fix: "Add `internal/netstate/doc.go` under card 11's Create and `docs/overview.md` under its Edit. In the Intent, say the doc names the package as lym's resolver of the state directory it hands to the moved packages, and give the package its line in the overview tree. `validate-plan --overlay` passes with both targets."
  - id: F6
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/17-nested-modules-in-impactset.md:975
    summary: "Card 17 says `deriveTargetSet` turns a root `go.mod` that does not parse into a whole fallback through `NestedModules`' error, but it does not fix the call order. Called after `listPackages`, the root `go list` has already failed on the same file and the existing go-list-failed fallback (`internal/impactset/targets.go:91-97`) fires first, so the new branch never runs."
    fix: "In card 17's Intent, state that `deriveTargetSet` calls `NestedModules` before it lists any module, so its parse error is the fallback's named cause. Alternatively, drop that sentence and say the existing go-list-failed fallback covers a root `go.mod` that does not parse."
  - id: F7
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/22-module-owner-guard.md:1263
    summary: "Card 22's process-start row bans `exec.Command`, `exec.CommandContext`, `os.StartProcess` and `syscall.ForkExec`, but a module file can take `spawn.Command`'s unstarted command and run it itself with `Start`, `Run` or `Output`, unlogged. Card 6 puts the logging duty only on callers outside the module, and card 22 states no bound for this path."
    fix: "In card 22, add this path to the bound the file comment states, beside the program name held in a variable. In card 6, have `spawn.Command`'s doc comment say that a caller inside the module starts the command only through `spawn.Run`."
---

### [BLOCKING] Module directory and path repeated as literals across the scan cards

**Location:** `_lym/plan/03-scans-take-module-owners.md:213`, with cards 2, 22 and 23

**Issue:** Card 3 declares `scankit.NetworkModuleDir = "lymnet"` and `scankit.NetworkModulePath`, and then in the same card spells `moduleTempDir = "lymnet/internal/tempdir/"` and `moduleLinkDir = "lymnet/internal/links/"`.
Card 2's guard checks the replace against the literal `./lymnet`.
Card 22's owner table and card 23's `repositoryDirectory` name `lymnet/...` paths and give no constant.
PATTERN-code-conventions binds every such path to one named constant.

### [MEDIUM] farmkit's import of the module's test support departs from D5 with no recorded decision

**Location:** `_lym/plan/00-overview.md#farmkit-imports-the-module-kit`

**Issue:** D5 says lym's tests may import the module's test support and no non-test lym file does.
`internal/testkit/farmkit/peers.go` imports `releasekit` today, and card 14 points it at `lymnet/testkit/netkit`.
Card 21 then writes a standing exemption for it into the testkit scan.
The decision record holds no Added after Discussion entry that allows this, so the parent has to rule.

### [MEDIUM] Whole-tree scans with no Roots already walk the module and name lym owners

**Location:** `_lym/plan/21-scans-walk-the-module.md:1197`

**Issue:** `scankit.Walk` with no Roots walks the repository root (`internal/testkit/scankit/scankit.go:267-269`), and `skipDirNames` does not hold `lymnet`.
Card 21's repository-wide search finds only scans that name their roots, so the unrooted walks were never listed.
Their failure lines tell a module file to use `internal/state` or `tiergate.Require`, which D7's owner rule replaces with the module's counterparts.

### [LOW] Tier-reader comments still say every test opens with tiergate.Require

**Location:** `_lym/plan/01-module-and-tier-check.md:145`

**Issue:** After card 1, `RequiredTier` accepts `tiercheck` too, but the `RequireImportPath` doc and the tiertags and tierpurity test docs still name `tiergate.Require` as the only form.

### [LOW] internal/netstate gets no doc.go and no overview line

**Location:** `_lym/plan/11-state-handed-in.md:3`

**Issue:** The new package's Create list holds only its two functions, and `docs/overview.md`'s package tree does not gain its line.

### [LOW] Card 17's parse-error fallback through NestedModules has no fixed order

**Location:** `_lym/plan/17-nested-modules-in-impactset.md:975`

**Issue:** If `NestedModules` runs after the root listing, the root `go list` has already failed on a `go.mod` that does not parse, so the branch the card describes is unreachable.

### [LOW] An unstarted spawn.Command can be run unlogged inside the module

**Location:** `_lym/plan/22-module-owner-guard.md:1263`

**Issue:** No row of the owner guard, and no stated bound, covers a module file that starts the `*exec.Cmd` from `spawn.Command` itself.

## Rejected

- affected-set finding 2 (card 11 and 14 import lines lie outside their member glyphs): the fork did not establish that a member glyph's scope excludes its file's import block, and a Go card that changes a member's calls changes that file's imports as part of the member's edit; the claim rests on an unverified premise.
- repo-invariants "not verified" note on helpers left with no caller after the moves: checked, and `proc.IsSpawnBusy`, `fsx.AtomicWriteBytes`, `lymtemp.MkdirTemp`, `state.UpdateJSON`, `lock.TryAcquireWriteLock` and `standalonestate.UserStateDir` each keep production callers outside the moved packages.
