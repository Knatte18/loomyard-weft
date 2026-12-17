---
format: 5
approved: true
language: go
---

# Plan: the lymnet farm layer

The farm server, its listener, its protocol and their test kit move from lym into the `lymnet` module, behind one job interface and plain data.
The module then holds two layers: a network layer that knows links, peers and releases, and a farm layer that is its first consumer.
The cards first give the module the base owners the farm's code needs, then cut the packages loose from lym in place, then move them, and last hold the result by tests.

## Card Index

1 — ssh-destination — the SSH destination parser leaves `farmcore` for the network layer
2 — spawn-lifecycle — `spawn` starts, waits on, detaches and adopts processes
3 — shared-file-locks — `filelock` gets the shared try and the bounded acquire
4 — store-git — `gitstore` gets the farm's four git acts
5 — module-log — `netlog` carries the module's log lines into lym's logger
6 — farm-names — `netdirs` declares the farm's names and `lymdirs` aliases them
7 — farm-language-facts — `farmlang`, the named fact sets, lym's builder and their contract test
8 — farmwire-move — the protocol becomes `lymnet/farmwire`, its layouts go to `farmlang`
9 — link-channels — the listener carries consumer channels by name, provisioning the first
10 — job-interface — `farmjob` declares the job interface
11 — farm-starter — the starter package, its helper role and the job stand-in
12 — farm-server-seams — the farm server takes jobs, languages, floors and temp directory from lym
13 — farm-modes — the farm modes become an entry point of the farm server's package
14 — live-farm-tests — the tests that need a built `lym` get a package of their own
15 — tests-onto-the-starter — the other farm tests run through the stand-ins
16 — farm-packages-move — listener, farm server and kit move into the module
17 — retire-root-copies — the root functions whose last caller moved go, with the tests that test only them
18 — sshd-container — a real sshd in a container tests the entry, the forced command and the forward
19 — module-layer-guard — the import guard and the PATTERN entries

## PATTERN changes

- `PATTERN-network-module` — adds: Writing network or farm code: in the `lymnet` module, importing no lym package, its network layer never its farm layer; lym reaches it through its API and its two interfaces; each owner a lym rule names has one module counterpart; tests use the module's test main. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output, save `lymnet`'s contract-tested stand-ins for lym; drive that module or move the test. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`; in `lymnet`, its counterparts. (test)
- `PATTERN-language-table` — changes: Choosing behaviour by a hub's language: only `langtable`'s rows; code only behind a declared kind, in one registry per concern that covers every kind; no row's file-name literal or named glyph alphabet elsewhere. (test)
- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable state under the user state dir; names only in `lymdirs`; temp via `lymtemp`; locks via `lock`, links via `fslink`. (test)
- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root; forced-command logins; home masked; own-user: subuids. (test)
- `PATTERN-fabric-boundary` — changes: Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in `destroy.go`, gc and expiry only in `housekeeping.go`, the board branch's rewrite only in `boltsquash.go`; hub writes via a hub `os.Root`. (test)
- `PATTERN-run-records` — changes: Writing a run's friction note, usage or project record: only its one writer; findings, ask answers, fixer records and reports, landing record and index row are tracked. (test)
- `PATTERN-github-auth` — changes: Calling GitHub: auth and gh only via internal/githubclient; issues only via lym selfreport create; pull requests and `internal/pullrequest` only in PR-Review, Finalize, `lym beam pr`, `lym beam ready` and pair teardown; no beam verb merges. (test)
- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup.
- `PATTERN-pair-remote` — changes: Record pushes, pair teardown, tag deletion: hub-round background push per repo on milestone or max age, records then code, yielding only to Bolt holds; only locked `pairteardown` tears down; only housekeeping expires archive tags. (test)

## Shared Decisions

### Decision: package-split

- **Decision:** The network layer is `farmwire`, `farmlisten`, `peerengine`, `lymrelease`, `sshdest`, `netdirs`, `netlog` and `spawn`.
  The farm layer is `farmserve`, `farmcaller`, `farmcore`, `farmlang` and `farmjob`.
  `farmcaller` is the farm half of today's listener: toolchain, dependency and lock-file provisioning.
- **Rationale:** D2 leaves the split to the plan.
  `farmjob` and `farmlang` stand apart so that the starter and `netkit` can import them without the farm server, whose in-package tests import both.
- **Applies to:** all cards

### Decision: decouple-in-place-then-move

- **Decision:** Every change of behaviour or signature happens while the packages lie under `internal/`.
  The move card then changes import paths, qualifiers and base packages alone.
- **Rationale:** A reviewer reads the seams as small diffs, and the move as renames.
- **Applies to:** cards 8 to 16

### Decision: one-interface-here

- **Decision:** This part declares the job interface only.
  The hub facts reader, its stand-in and its contract test are the peer service's part, since the peer service is its one caller.
  This part hands in no boot id file path either; the peer service's part adds it with its first reader.
- **Rationale:** The decision record's Goal places the reader in `peer-service-pairing`, and its added decision on the boot id file places the path there.
- **Applies to:** cards 10, 12, 13

### Decision: channels-by-name

- **Decision:** A link's consumer registers a `Channel` with a name and the frame types it takes.
  The farm's provisioning is the first one; leases, runs and releases stay the listener's own.
- **Rationale:** D2 asks that a later consumer add a channel and no change to the network layer's code.
  The frames the farm exchanges keep their numbers, so no protocol version moves.
  `PATTERN-network-module`'s background holds the list of the frame types each channel takes, and `farmlisten.Run` refuses two channels that claim one type.
- **Applies to:** cards 8, 9, 16

### Decision: lease-client-in-the-module

- **Decision:** The client of the listener's socket moves from `gateslot` to `farmlisten`.
  `gateslot` keeps the pool, the chooser, the config and the language facts' builder.
- **Rationale:** The record's added decision moves it: the moved tests lease through this client, and it speaks the listener's protocol rather than choosing slots for the hub.
- **Applies to:** card 16

### Decision: helper-role-by-command-line

- **Decision:** A copy of a test binary serves the farm modes when its first argument is a farm mode word.
  The helper-role variable selects a role by name, and the container's forced-command script sets it to the `farm` role, as D6 says.
- **Rationale:** An own-user runner starts with an environment of `PATH` alone, so a variable would not reach it.
- **Applies to:** cards 11, 15, 18

### Decision: tests-that-stay-in-lym

- **Decision:** `internal/farmlive` holds the farm tests that need a built `lym`: those that install or push a release, and those of what `gaterun` does in a run.
  It is a test-only package beside the packages the record's Scope lists.
- **Rationale:** The record keeps the release tests in lym on `lymbin`.
  The module's stand-in runs commands directly and models no guard, stray file or prebuild, so those rows prove nothing there.
  A package of their own keeps their time out of `cmd/lym`'s budget.
- **Applies to:** cards 14, 15

### Decision: overview-headroom

- **Decision:** One card writes the added entry and every changed one, so its step leaves `PATTERN.md` no larger than it was.
  The eight entries the record shortens make room for the added line and the two that grow.
- **Rationale:** `PATTERN.md` already stands past the headroom line, so each card's own step may not grow it.
- **Applies to:** card 19

### Decision: tier0-budget

- **Decision:** The cards' tier0 estimates sum to about one second, against the budget of 60.
- **Applies to:** cards 3, 7, 8, 9, 11, 12, 13, 18, 19

## Rename mechanic

1. For a file pair (both sides file self glyphs or paths), run `git mv <old> <new>` FIRST, before any other change to the moved file.
2. Then make ONLY surgical edits (package declaration, imports, identifier
   retargeting) — no unrelated rewrites.
3. A genuinely new file with no predecessor belongs in a separate `Create` card, never folded
   into the `Rename` pair.
4. Never write the relocated file from scratch and delete the original — that loses
   git history exactly as an unstructured create+delete pair would.
5. For a symbol pair, run the hub's structure-aware rename tool the implementer prompt names (`language.rename_tools`), never a text or regex replace, then grep for zero remaining old-name references and confirm the symbol's doc comment opening names the new name.
