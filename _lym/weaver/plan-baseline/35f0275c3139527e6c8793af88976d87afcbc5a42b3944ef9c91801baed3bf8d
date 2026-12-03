---
format: 5
approved: true
language: go
---

# Plan: closed area Stage 1 — supervisor, Landlock ABI 9 ruleset, attach client, in-area engines, token and relay

Build Stage 1 of the closed area on Landlock ABI 9 (D1 to D7, D9 to D12, D14's Land skip, D15 to D17), over the creel part's exports already in the tree:
`areaengine`'s hub key, area file path, scope names and inside test, and `hubregistry`'s area registry and hub directory.
A hub whose area file exists boots its tmux server under one supervisor, whose launcher applies one Landlock ruleset and a static seccomp filter that every pane inherits;
the operator's attach client runs under the same restriction, host-side lym refuses over the hub, and the memory caps, engine config directories, GitHub token and Slack relay work through the supervisor or the area's own files.
With no area file every path behaves as today.

## Card Index

1 — lymtemp-area-root — the per-hub area root `lyma-<uid>-<h>` in lymtemp, and a run directory under it taken as the root
2 — area-file — the area file type and loader, and the area's state, token and engine directory names
3 — area-ruleset — the pure ruleset, the start's write-grant checks and the marketplace check
4 — area-restrict — the kernel check and the no_new_privs, Landlock and seccomp restriction sequence
5 — open-beneath — openat2 helpers that never follow a link under a hub or area root
6 — area-env — the area's and the attach client's allow-listed environments
7 — supervisor-protocol — the supervisor's verb protocol, record and client, and the launcher's start request
8 — host-processes — find a hub's host-side tmux server, creel daemon and lym processes from /proc
9 — proc-area-scopes — bus scope operations and the memory caps' routing through an installed area capper
10 — runproc-end-listed — an end verb over records a caller read through a descriptor
11 — area-supervisor — the supervisor, the launcher and the boot verb
12 — area-cli-start — `lym area` with init, show, start and the hidden supervise, exec and boot-session
13 — area-stop-and-flow — `lym area stop` and the broad tier2 flow test
14 — reed-area-boot — reed's cold-server spawn for an area hub through start or boot
15 — area-memory-caps — the cap-memory and kill-scope verbs and their in-area client
16 — area-attach — the operator's attach client under the area
17 — host-refusal — host-side lym refuses over an area hub, wherever the hub comes from
18 — spawn-site-refusals — dobby and creel daemon spawns refuse from outside an area hub's area
19 — claude-area-config — Claude Code's config directories under the hub inside an area
20 — codex-area-home — Codex's home under the hub inside an area, and the tier3 engine sessions test
21 — area-github-token — the area's own GitHub token and git credential helper
22 — area-slack-records — an area hub's Slack records across the boundary and the symlink-safe forwarding read
23 — area-slack-relay — the supervisor-owned relay and the slack-relay verb
24 — land-deploy-skip — the Land row skips the deploy inside an area with the hand-route notice
25 — area-docs — README claims and non-claims, overview, glossary and study preamble
26 — area-pattern — the PATTERN lines and D17's background changes

## Shared Decisions

### Decision: import direction and seams

- **Decision:** `areaengine` imports `proc`, `lymcwd`, `reedengine`, `logger` and `state` (its current dependency set), so `proc` and `lymcwd` cannot import it:
  `proc` gets an installable `AreaCapper` (card 9) and `lymcwd` an installable hub guard (card 17), both installed by `cmd/lym`'s root pre-run.
  `areacli` imports `areaengine`, `hubregistry`, `hubgeom`, `slackengine`, `reedengine`, `lymtemp`, `proc` and `runproc`, and never a `*cli` package;
  `reedcli`, `creelcli`, `slackcli` and `machinecli` import `areacli`, and `lym area slack-setup` is mounted from `slackcli` by `cmd/lym` (card 22).
  `hubgeom`, `slackengine`, `creelengine`, `orchengine` and the two engines import `areaengine` directly;
  `githubclient` and `battenshed` take the inside answer through seams that `cmd/lym` and `battencli` set (cards 21, 24).
- **Rationale:** no import cycle, and each seam's production value is set in one place.
- **Applies to:** cards 9, 12, 14 to 24

### Decision: inside is decided by the inside test alone

- **Decision:** every inside-an-area branch asks `areaengine.HostProc().Self()`, never the environment or a hub file (D3).
  The engines' area directory comes from `LYM_AREA_DIR`, which the supervisor sets and the env module cannot (card 6); it only places a directory inside the agent's own grants.
  Seams that carry the inside answer (`LandDeps.InsideArea`, the engines' `areaDir`, `githubclient`'s `areaTokenFile`, the relay starter's `inside`) read as outside when nil or empty;
  the production constructor or wiring sets them (`claudeengine.New`, `codexengine.NewFromConfig`, `battencli`'s `landDeps`, `productionStarter`, `cmd/lym`'s `installAreaSeams`),
  so an existing test answers the same when a gate runs it from a pane of an area.
- **Rationale:** D3 forbids taking the inside decision from the environment; the directory placement grants nothing; a test's hand-built receiver must not change answer with the machine it runs on.
- **Applies to:** cards 6, 9, 15, 19 to 24

### Decision: what an area hub is

- **Decision:** a hub is an area hub while its area file exists or a scope of its area holds a process (D2), answered by `areaengine`'s `Proc.IsAreaHub` (card 2).
  Every hub lookup of an area verb (`FindAreaHub`), reed's boot, attach, Slack's geometry, the spawn-site guards and the host refusal use it, so a hub whose area file is gone while a pane lives is still found, refused over, and stoppable with `lym area stop`.
- **Applies to:** cards 2, 12 to 18, 22

### Decision: packages beyond the record's list

- **Decision:** cards also change `internal/lymdirs` (one name constant, `PATTERN-lym-files`: names only via `lymdirs`) and `internal/lymcwd` (the guard seam in its resolver, `PATTERN-cwd-resolution`: only `lymcwd` resolves a cwd).
  `internal/dobbyengine` is not changed: dobby's spawn refusal sits in `hubgeom.DobbyStart`, which wires its spawn.
  Card 22 also changes `internal/creelengine`, whose socket dials D3's symlink rule binds for host creel daemons, and `internal/configengine`, whose `Dirs` gains the opener the relay's config read goes through (`PATTERN-config-layers`: only `configengine` reads layer files);
  card 23 changes `internal/beamcli` and `internal/orchengine`, whose presence reads go through the `slack-relay` verb inside an area;
  card 24 changes `internal/battencli`, which wires the Land row's deps.
- **Rationale:** the PATTERN entries bind where the change lands; the record's package list names the part's reach.
- **Applies to:** cards 2, 17, 18, 22, 23, 24

### Decision: tests

- **Decision:** pure cores are tier0; spawns of a built lym are tier1; everything that needs a real Landlock ABI 9 kernel, a real user bus and tmux is one broad tier2 test, `internal/areacli_test#TestArea` (created on card 13, widened by cards 14 to 17, 21 and 23), skipping with a message naming the missing ABI 9 or user bus, as the Constraints admit;
  the tier1 `internal/areacli_test#TestAreaCLI` (card 12, widened by cards 13 and 23) and `cmd/lym#TestAreaHubRefusal` (card 17) cover what needs no ABI 9 kernel;
  D10's real sessions are one tier3 test (card 20).
  Dobby's spawn refusal (card 18) and reed's outside boot branch (card 14) are fail-loud wiring guards behind D7's refusal, with no reaching test;
  the creel daemon's spawn refusal (card 18) is a guard behind `hubDirectory.Startable` and D7's refusal that another hub's outbound worker reaches only for an area hub no registry entry lists yet or while the records cannot be opened, with no reaching test.
  The tier0 estimates sum to about 2.6 seconds of the 60-second budget: cards 1 (0.05), 2 (0.15), 3 (0.3), 4 (0.05), 5 (0.2), 6 (0.1), 7 (0.5), 8 (0.3), 10 (0.05), 11 (0.1), 15 (0.1), 16 (0.05), 17 (0.1), 19 (0.2), 20 (0.1), 21 (0.05), 22 (0.1), 23 (0.05), 24 (0.05).
- **Applies to:** all cards

### Decision: what Stage 1 leaves to the host-exit part

- **Decision:** D13's verbs (`window`, hibernate, `lym area deploy`) and the halves of criteria that name them are the host-exit part's; this plan exports the verb protocol and client (card 7), the launcher's start request (card 7) and the area file type and loader (card 2) for it.
- **Applies to:** cards 2, 7, 17

### Decision: lifecycle.go stays inside its ratchet

- **Decision:** `internal/reedengine/lifecycle.go` is ratchet-listed; card 6 moves the two env strippers out and card 14 moves `serverSpawnArgv` out to pay for its branch, each lowering the ratchet entry to the new count.
- **Applies to:** cards 6, 14

## PATTERN changes

- `PATTERN-closed-area` — adds: Running a hub in an area: booted only via its supervisor; one Landlock ruleset per hub is its connect barrier, its socket grants derived by `areaengine` from lym geometry and the area file only it reads; a host exit only as a supervisor verb, never an area's command line.
- `PATTERN-child-processes` — changes: Starting or ending a process: logged via `internal/logger`; its starter waits on it, bar a double fork's middle; a run's processes register in and end only via `internal/runproc`, orphans via `EndProcess`; lym named via `selfexec.LymBinary`; only an area supervisor subreaps.
