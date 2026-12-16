---
format: 5
approved: false
language: go
---

# Plan: the lymnet module

Create the network module at `lymnet/`, with its own base owners, test main, tier check and test-support package.
Move the farm decisions, the release package and the peer record into it, and point every lym importer at the module.
Make the gate run the module's tests, the farm provision its dependencies, and the repository-wide scans cover its tree.

The cards run in four groups: the module with its harness and owners (1–10), the moves (11–16), the gate and the farm (17–20), and the scans and rules (21–25).

## Card Index

1 — module-and-tier-check — create lymnet with its tier check, and read a test's tier through either check
2 — module-go-mod-guard — hold the module's path, requirements, versions and go line with one guard
3 — scans-take-module-owners — accept the module's test main, hermetic git, temp and link owners in the whole-tree scans
4 — module-test-main — add the module's test main, over its lock and temp directory owners, and its own package scan
5 — module-records — add the owner of tolerant JSON records and atomic writes
6 — module-spawn — add the owner of process starts, logging through a function lym hands in
7 — module-links — add the owner of filesystem links
8 — module-watch — add the owner of file watches
9 — module-tree-store-git — add the owner of git on the farm's tree store
10 — module-names — declare the module's path names, with lymdirs taking the shared ones from there
11 — state-handed-in — hand the state and temp directories in from lym
12 — contract-test-home — keep the Claude Code contract test in lym
13 — farmcore-move — move the farm decisions into the module
14 — lymrelease-move — move the release package and its test kit into the module
15 — peerengine-move — move the peer record, offers, policy and setup script into the module
16 — lymdirs-names-retired — delete the names only the moved packages read
17 — nested-modules-in-impactset — derive targets over every module the root builds with
18 — gate-runs-nested-modules — run nested modules on a whole run and for an explicit target
19 — green-base-per-module — require every module's whole pass for a diff base
20 — farm-provisions-every-module — name every module's go.sum versions to the farm
21 — scans-walk-the-module — walk lymnet in the rooted scans and the testkit scan
22 — module-owner-guard — fail a module file that does an owner's work elsewhere
23 — upkeep-guards-over-the-module — cover the module in the test-only code and cross-compile guards
24 — file-length-over-the-module — bind the module's files to the line cap
25 — test-speed-names-the-module — state the module's side of the test rules

## Shared Decisions

### Decision: module-layout

- **Decision:** A package lym calls, or hands something to, is public: `farmcore`, `lymrelease`, `peerengine`, `netdirs`, `spawn` and those under `testkit`.
  The other owners lie under `lymnet/internal`, which lym cannot import.
  Each module concern has one owner: `records`, `filelock`, `tempdir`, `links`, `watch`, `spawn`, `gitstore` and `netdirs`.
- **Rationale:** D4 asks for one owner per concern, and the compiler keeps lym out of the ones it has no business in.
- **Applies to:** cards 4 to 10, 14, 15 and 22

### Decision: handed-in-values

- **Decision:** The module reads no environment variable to find lym's state or temp directory.
  Lym hands in the state directory as an argument, the install's temp directory as `lymrelease.Machine.TempDir`, and the log function through `spawn.SetLog`.
  The test main is the one place that reads and sets such variables, for the tests alone.
- **Rationale:** D4 gives the module the path names under the base directories lym hands in, and nothing above them.
- **Applies to:** cards 4, 6, 11, 14 and 15

### Decision: which-nested-modules-count

- **Decision:** The gate, the derivation and the farm take in a nested module only when the root `go.mod` replaces it with a path inside the repository.
  `impactset.NestedModules` is the one reader of that rule, and no gate code names `lymnet`.
- **Rationale:** Such a module is part of the root's build; another hub's unrelated nested module keeps today's behavior.
- **Applies to:** cards 17 to 20

### Decision: versions-and-go-sum

- **Decision:** A card that changes what the module imports first runs one `go get` in `lymnet` that names every module it adds, the indirect ones included, at the version the root `go.mod` requires.
  It then runs `go mod tidy` in `lymnet` and at the root, and commits both modules' files.
  Tidy alone would take an indirect module at the lower version a dependency names, which the guard on `lymnet/go.mod` refuses, while it keeps a higher version already listed.
  `golang.org/x/sys` is such a module, under both `fsnotify` and `golang.org/x/crypto`.
  Every module stands at lym's version, so the module cache already holds it.
- **Applies to:** cards 4, 8 and 15

### Decision: what-waits-for-later-parts

- **Decision:** This part writes no exemption or import ban for the module's starter package, no slot pool owner and no `farmkit` move; `lymnet-farm-layer` brings them.
  `links.Create`, `watch` and `gitstore` have no production caller until then, which the test-only code guard's temporary entries record.
  `PATTERN-network-module` is not among this record's PATTERN changes, so no card adds it.
  It falls to the part of the Sketch whose record declares it; until then the package comments state each owner's contract.
- **Applies to:** cards 7, 8, 9, 21 and 23

### Decision: farmkit-imports-the-module-kit

- **Decision:** `internal/testkit/farmkit` is the one lym package whose non-test files may import the module's test support.
  It is itself test support, and it imports the release kit today; the exemption ends when `lymnet-farm-layer` moves it.
- **Rationale:** D5 keeps the module's test support out of lym's programs, which a kit never enters, since the testkit scan bars a lym production file from importing one.
- **Applies to:** cards 14 and 21

### Decision: releasekit-moves-whole

- **Decision:** All of `internal/testkit/releasekit` becomes `lymnet/testkit/netkit`.
  Only the contract test that drives Claude Code stays in lym.
- **Rationale:** Every function of the kit stands on the release package alone, and lym's tests may import the module's test support.
- **Applies to:** cards 12 and 14

### Decision: gates-of-this-run

- **Decision:** This run's gates run the installed `lym`, which predates cards 1 and 17 to 20.
  A card's and a batch's gate reach the module's packages through the plan's targets, while a diff that touches the module falls back to a whole run of the root alone.
  The installed tier lint does not know `tiercheck`, so a key that lists it can flag an uncommitted module test file;
  such a finding is false when the test opens with `tiercheck.Require`.
  The way past it is to commit the file and run the same gate call again, since that lint reads only what differs from HEAD.
- **Applies to:** every card that changes a file under `lymnet`

### Decision: tier0-cost

- **Decision:** Each card that adds or widens a `tier0` test states under 1 second, and the plan stays under 20 of the 60 seconds its budget allows.
- **Applies to:** all cards

## PATTERN changes

- `PATTERN-file-length` — changes: Production Go file under `internal/`, `cmd/` or `lymnet/`: at most 1000 lines; a file the ratchet lists may only shrink. (test)
- `PATTERN-test-speed` — changes: Tests: via `lym gate test` by key; one `tiergate.Require` tier (`lymnet`: its tier check), lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget. (test)

## Rename mechanic

1. For a file pair (both sides file self glyphs or paths), run `git mv <old> <new>` FIRST, before any other change to the moved file.
2. Then make ONLY surgical edits (package declaration, imports, identifier
   retargeting) — no unrelated rewrites.
3. A genuinely new file with no predecessor belongs in a separate `Create` card, never folded
   into the `Rename` pair.
4. Never write the relocated file from scratch and delete the original — that loses
   git history exactly as an unstructured create+delete pair would.
5. For a symbol pair, run the hub's structure-aware rename tool the implementer prompt names (`language.rename_tools`), never a text or regex replace, then grep for zero remaining old-name references and confirm the symbol's doc comment opening names the new name.
