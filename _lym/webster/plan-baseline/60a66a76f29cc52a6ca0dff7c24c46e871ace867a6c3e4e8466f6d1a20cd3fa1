---
format: 5
approved: true
language: go
---

# Plan: Farm core — lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move

The gate's tier attempt moves from `internal/gatecli` into `internal/gaterun` behind an executor seam whose local form keeps every behaviour.
A new farm server program, `cmd/lymfarm`, built static and installed beside `lym`, dials the hub's listener and holds one authenticated, heartbeated connection over `internal/farmwire`'s frozen handshake.
`lym gate farm pair` prints the one PowerShell command that installs the start script on Septim and writes `gate.farm.listen`, and `lym gate farm listen` serves the farm.
The run files the board note for the Septim trial.

## Card Index

1 — lymdirs-farm-paths — name every farm path in internal/lymdirs
2 — runproc-listener-role — add the farm listener's runproc role, spared at a subject's end
3 — gate-farm-keys — add gate.farm.enabled and gate.farm.listen to the gate config
4 — gaterun-child — move the tied child into internal/gaterun
5 — gaterun-guards — move the watchdog, memory guard, process cap and cap lines behind gaterun.RunCommand
6 — gaterun-prebuild-stray — move the prebuilt lym and the stray-file check into internal/gaterun
7 — gatecli-executor-seam — run each tier attempt through an executor seam with its local form
8 — farmwire-messages — create farmwire's proofs, session keys and frozen messages
9 — farmwire-conn — add the MAC'd, capped, heartbeated connection and run mux
10 — selfexec-farm-binary — find lymfarm beside lym
11 — farmserve-serve — the farm's serve mode: lock, pairing store and dial loop
12 — lymfarm-main — the lymfarm program and its test build
13 — farmlisten-listener — the caller-side listener and its state
14 — deploy-installs-lymfarm — build lymfarm static and install it before lym
15 — gate-farm-listen — lym gate farm listen and the farm in lym gate status
16 — gate-farm-pair — lym gate farm pair: token, kept binary, listen address and the pasted command
17 — pattern-cli-cobra — PATTERN-cli-cobra names cmd/lymfarm
18 — septim-trial-note — file D21's board note for the Septim trial

## Shared Decisions

### Decision: no symbol renames

- **Decision:** The hub's `language.rename_tools` is empty, so the move into `internal/gaterun` uses file `Rename` pairs only.
  A moved member that `gatecli` calls gets its exported name in the moved file by hand, declared as a `Create` handle; every other moved member keeps its name.
  `gatecli` keeps the names its other code and tests use through constants declared as `gaterun`'s.
- **Rationale:** A symbol pair needs the rename tool; a file pair needs `git mv` alone and keeps history.
- **Applies to:** cards 4, 5 and 6

### Decision: scope of this part

- **Decision:** The farm lease and chooser, the per-run 8 MiB buffer, the runner, the run user and uid drop, `--probe`, the bootstrap fetch, the kept previous binary and the handoff to a running server are later parts'.
  The start script in this part writes nothing but the pairing it holds and execs the installed server; a start that finds the server's lock held exits naming the running server's pid and the command that stops it.
  With no root step in this part, the server needs no non-root test option yet;
  every test still starts a server, directly or through the start script, in an unprivileged user and mount namespace through `internal/testkit/lymbin`'s `StartFarm`, as the Constraints ask.
- **Rationale:** The decision record's Takes line builds these clauses of D1, D2, D3 and D6 here and leaves the rest of D4 and D7 to D11 to farm-tier-run and farm-pair-bootstrap.
- **Applies to:** cards 11, 12, 13, 15 and 16

### Decision: the server's install directory is its own

- **Decision:** `lymfarm serve` takes the directory of its own executable as its install directory: its lock, pid file and pairings sit beside it.
  The pairing names the install directory the start script writes to, `lymdirs.FarmInstallDir` in production, so a test runs the start script and the server against a directory it names, with no flag.
- **Rationale:** The Constraints have a test run the start script without the `wsl` prefix against a directory the test names, and the server takes its lock before it reads the pairing, so the directory cannot come from the pairing.
- **Applies to:** cards 11, 12, 13, 15 and 16

### Decision: a lost connection redials within a second

- **Decision:** The server redials after a lost connection at once when 1 s has passed since the previous dial's start, and otherwise once it has;
  only a pass in which no candidate completes the handshake waits the 1 s to 30 s backoff.
- **Rationale:** A caller restart is reached within a second, a connection that ends right after its handshake never spins the dial loop faster than once a second (`PATTERN-daemon-wakeups`), and D3's reconnect test waits out no backoff.
- **Applies to:** cards 11 and 13

## Rename mechanic

1. For a file pair (both sides file self glyphs or paths), run `git mv <old> <new>` FIRST, before any other change to the moved file.
2. Then make ONLY surgical edits (package declaration, imports, identifier
   retargeting) — no unrelated rewrites.
3. A genuinely new file with no predecessor belongs in a separate `Create` card, never folded
   into the `Rename` pair.
4. Never write the relocated file from scratch and delete the original — that loses
   git history exactly as an unstructured create+delete pair would.
5. For a symbol pair, run the hub's structure-aware rename tool the implementer prompt names (`language.rename_tools`), never a text or regex replace, then grep for zero remaining old-name references and confirm the symbol's doc comment opening names the new name.

## PATTERN changes

- `PATTERN-cli-cobra` — changes: Adding or wiring a CLI module: a cobra subtree under one root in `cmd/lym/main.go`; standalone wiring only through `internal/cliwire`; the farm server `cmd/lymfarm` (new) is the one other program. (test)
- `PATTERN-test-isolation` — changes: lymbin's os/exec exemption covers the go build of ./cmd/lym and ./cmd/lymfarm, and starting a built lymfarm or its start script in an unprivileged user and mount namespace, ended at cleanup.
