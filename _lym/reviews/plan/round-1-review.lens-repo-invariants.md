```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over cards 1–19 (test seams and tier tags, doc text a card falsifies, card order against each card's own gate).

**Per card, each invariant checked**
- Card 1: doc text holds, since `farmcore/doc.go`, `PATTERN-leaf-packages.md`, `PATTERN-cli-cobra.md` and `docs/overview.md` are all edit targets. No seam or tier change. Order holds.
- Card 2: tier holds (one tier1 test in `spawn_test.go`). **Test-only code is broken:** `Start`, `Wait`, `Output`, `Reap`, `Detach`, `StartTime` and `AdoptChildren` have no production caller until card 16, and the card adds no `testOnlyCodeAllowed` entry for them (F1).
- Card 3: tier holds (tier0, an existing test). **Test-only code is broken:** `TryAcquireShared`, `AcquireWithin` and `ProbeGrace` have no caller until card 16 (F1).
- Card 4: tier holds (tier1, an existing test). **Test-only code is broken:** `InitEmpty`, `TakePack`, `CheckOutTree`, `VersionLine` and the unexported `run` have no production caller until card 16, and the allowlist names only `gitstore.Run` and `environ` (F1).
- Card 5: **test-only code is broken:** `netlog.Debug`, `Info` and `Warn` have no caller until card 16 (F1). Doc holds, since the card edits `docs/overview.md`.
- Card 6: the lymdirs names the farm code uses, less those `netdirs` already holds, are each in the card's list. `lymdirs/doc.go` is a target. Holds.
- Card 7: tier holds (`farmcontract_test.go` is tier0). Doc holds (`gateslot/doc.go`, `netkit/doc.go`, `PATTERN-language-table.md`). **Test-only code is broken:** `gateslot.FarmFacts` has only a test caller until cards 9 and 12; the card itself says "no production caller yet reads the facts" (F1).
- Card 8:
  - The seam markers in `pairing_test.go` move with it and are restated as `lymnet/farmwire#&lt;Type&gt;`. Held.
  - The route allowlist matches today's production importers of `farmwire` (`cmd/lym`, `farmlisten`, `farmserve`, `gatecli`, `gateslot`, `farmkit`) plus `lymnet/farmlang`. Held.
  - **Doc text is broken:** `farmwire/doc.go` still documents `DependencyLayout` as a farmwire type (F2).
- Card 9:
  - Every gatecli caller of the changed signatures is a target: `runFarmListen` (`farm.go:382`), `farmExtraToolchains` (`farm.go:483`), `anchorToolchainLine` (`pair.go:387`), `worktreeTree.Toolchain` (`farmattempt.go:260`), the `execution` methods (`farmchoice.go:577–630`) and `farmBar` (`farmroute.go:215`). Held.
  - The hand-built `DependencySource` in `farmattempt_integration_linux_test.go:91` lies in the listed `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree`. Held.
  - The new `toolchaincause_test.go` is tier0. Held.
- Card 10: `farmjob` joins the route list, and the card edits `docs/overview.md`. Held.
- Card 11: `farmstart` imports farmwire through `RunResult` and joins the route list. `internal/testkit/doc.go` and `PATTERN-test-isolation.md` are targets. Held.
- Card 12: the `farmserve.Options` and `RunnerOptions` callers in `cmd/lym/farm.go` (`farmServeOptions:358`, `farmRunAttempt:443`) and `provision_test.go`'s `LackingPackages` are targets. The new test file is tier1, and `farmserve/doc.go` is a target. Held.
- Card 13: `farmserve/doc.go`, `PATTERN-cli-cobra.md` and `docs/overview.md` are targets. Held.
- Card 14: every new file states its tier, and `PATTERN-lym-release.md`, `PATTERN-test-isolation.md` and `docs/overview.md` are targets. Held.
- Card 15: no new tier is introduced, and the moved files state tier1. Held.
- Card 16:
  - The path-keyed lists are all targets: `unboundedWaitFiles` (`cmd/lym/daemonwakeups_test.go:75–84`), `literalExemptions` (`langtable/literalscan_enforcement_test.go:31–34`) and `moduleTestkitImporter` with its row (`internal/testkit/enforcement_test.go:24,132`). Held.
  - The `testOnlyCodeAllowed` cleanup is only partial (F1).
- Card 17: `gitrepo/doc.go` (lines 175 and 183 name the three methods) is a target. Held.
- Card 18: `sshdskip_linux_test.go` is tier0 and `testmain_test.go` is untagged. `PATTERN-gate-farm.md` and `PATTERN-test-speed.md` are targets. Held.
- Card 19: `PATTERN.md` and the backgrounds are targets. Whether its layer guard passes on the tree card 16 leaves is not checked here; that question belongs to the focus entry on cards 9 and 16.

**Findings**

**F1 — BLOCKING, consistency**
- Location: cards 2, 3, 4, 5 and 7, and `cmd/lym#testOnlyCodeAllowed`.
- Summary: these cards add production functions that only tests call until cards 9, 12 or 16, and none of them adds a `testOnlyCodeAllowed` entry. That breaks `PATTERN-test-only-code` in every commit between the card and the one that wires a caller.
- Why no gate catches it: the guard is `//lym:only upkeep` and tier1. Card 17 says the same: it runs at upkeep alone.
- Evidence: `cmd/lym/testonlycode_linux_test.go:19–25` lists every lymnet function that has no caller yet, with the `networkNoCaller` reason, function by function (`watch.*`, `gitstore.Run`, `gitstore.environ`). Lines 116–118 show `//lym:only upkeep` and `tiergate.Require(t, 1)`; line 143 calls `allowed.RequireNoStale(t)`.
- Second gap: card 16 says only that the allowlist "loses the `watch` and `gitstore` entries". It names no removal for entries cards 2–5 and 7 would add, so with those added, `RequireNoStale` fails at the next upkeep.
- Fix:
  - Card 2 adds `testOnlyCodeAllowed` entries with `networkNoCaller` for `Start`, `Wait`, `Output`, `Reap`, `Detach`, `StartTime` and `AdoptChildren`.
  - Card 3 adds entries for `TryAcquireShared` and `AcquireWithin`.
  - Card 4 adds entries for `InitEmpty`, `TakePack`, `CheckOutTree`, `VersionLine` and `run`.
  - Card 5 adds entries for `netlog.Debug`, `Info` and `Warn`.
  - Card 7 adds an entry for `gateslot.FarmFacts`.
  - The card that writes each function's first production caller drops that entry: card 9 or 12 for `FarmFacts`, card 16 for the rest.

**F2 — LOW, consistency**
- Location: card 8, `lymnet/farmwire/doc.go` (renamed from `internal/farmwire/doc.go`).
- Summary: the package doc says that "the DependencyLayout of the language's dependency kind, which both ends read, holds that root's layout". Card 8 moves `DependencyLayout` and its registry to `lymnet/farmlang/layout.go`, so the network layer's doc now describes a farm-layer type as its own. The card lists `doc.go` only as a rename with surgical edits.
- Evidence: `internal/farmwire/doc.go:69`.
- Fix: card 8's Intent states that the passage names `farmlang.DependencyLayout`, or drops the layout from the protocol doc and leaves it to `farmlang`'s doc.

**Tool calls** (seven, one past the cap of six):
1. Grepped `pattern/`, `PATTERN.md` and `docs` for farm package names: to find doc text naming paths that move.
2. Grepped root Go files for path-keyed lists naming farm files: to find guard lists no card names.
3. Read the package doc comments of the packages the cards touch: to check for doc text the cards falsify.
4. Read the route test's allowlist, the `lym:seam` markers and the farmwire doc mentions: to check the seam and route invariants.
5. Grepped the callers of the signatures cards 9 and 12 change: to check whether each card can pass its own gate.
6. Found the enclosing functions of four call sites: to match them with the cards' targets.
7. Found the enclosing function of `gatecli/farm.go:382` and read `testOnlyCodeAllowed`: to check the test-only-code invariant.

No throwaway repository created.
