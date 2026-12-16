---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:81
    summary: "D3 admits `drift defer <slug>`, but the child's own caller check (`checkParentCaller` in `internal/driftcli/amend.go`) admits only an empty strand name, an orch on the run's beam chain, or the run's parent, and has no sandbox permit; with D7 setting the caller's task strand name, every brokered `drift defer` is refused, so the row the entry asks for is dead and D3's Rationale premise that the child's guards admit the admitted verbs is false for it."
    fix: "In D3, add one Decision sentence that `drift defer`'s caller check also admits a caller that `sandboxhub.RunMayWrite` permits for the hub of the run's worktree, as `tendercli.refuseCaller` does since commit e1fe472e8 (check the reach first, then the sandbox permit only for a call the reach refuses; a failed permit read refuses naming its cause). Name `internal/driftcli/amend.go` (`callerBy`, `checkParentCaller`) and `internal/driftcli/doc.go`'s Amend and defer section as the places it changes, and add `drift defer` through `lym sandbox` to the tier 2 smoke criterion in `## Acceptance criteria`. If the writer instead drops the row, remove `drift defer` from D3's Writes list and say in D3 that drift deferral stays with the sandbox's orch or the operator."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:65
    summary: "The slug is caller text that D2's Bound does not list, and D3's rule that a slug with no worktree is refused names no mechanism; `lymcwd.NamedWorktree` validates nothing and needs no worktree to exist, so a slug such as `../<other hub>/<worktree>` that names an existing directory would let D7 run an untented host child, `loom resume` included, and D6 open its roots, in a hub the caller's hub does not list, breaking D1's and D6's Bounds."
    fix: "In D2's Bound, list the slug as caller text. In D3, replace the slug rule with: a slug is admitted only when it equals the name of a task worktree the sandbox hub's fabric lists on this machine, compared as a plain name with no path separator and no `..`, judged on the host before `lymcwd.NamedWorktree` builds its location; anything else is refused before anything runs, naming `board list`. Add to the tier 0 admission criterion a row refusing a slug with a path step."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:87
    summary: "D7 puts the caller's `LYM_STRAND_NAME` in the child, and `loom resume` on a halted run starts the driver through `spawnDetachedDrive` (`internal/loomcli/drivewiring.go`), an `exec.Command` with no `Env`, so the sandbox run's detached driver carries another hub's task strand name for its whole life (hub events, `KeepWarm`, `CodeRunConfinement`'s account lookup and the run-agent board guards all read it); D3 also says the driver relaunches through the sandbox's own reed, but it is a detached process and only the status pane goes through reed."
    fix: "In D7, add that the strand name reaches only the child's own guards: a process the child detaches gets no `LYM_STRAND_NAME`, which `spawnDetachedDrive` in `internal/loomcli/drivewiring.go` ensures by setting its command's environment to its own minus that variable; add that the detached driver outlives the child and the daemon's stop, by design. In D3, rewrite the `loom resume` sentence to say it wakes a parked driver or starts a detached `lym loom drive` in the sandbox's task worktree, whose sessions start under the sandbox's own tent policy. Unverified: that the driver's session launches read the sandbox's tent policy rather than the environment; read the driver's launch path before writing that clause."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:56
    summary: "D2's Bound passes the payload into the child's argv after the row's fixed verb path and leaves parsing to the verb, so a payload that opens with `-` is parsed by cobra as a flag and bypasses D3's flag table; `lym board` has a hidden persistent `--board-path` (`internal/boardcli/cli.go`) that points a verb at another board directory."
    fix: "In D2's Bound, add that the host places `--` after the row's fixed verb path and declared flags and before every caller positional (slug and payload), so no caller positional is parsed as a flag; add a row to the tier 0 admission criterion for a payload opening with `-`. Unverified: which rows' arity lets such a payload run today."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:104
    summary: "D4 refuses Executable, Sourced file and lowered Confinement keys and the `env` and `creel` modules, but leaves `configengine.CategoryGuard` keys writable with no stated bound, though that category is a key that switches off or hollows a guard, a review or an approval gate; examples are `shuttle.deny_python`, `codex.writable_roots`, `fabric.secret_paths`, `darn.tree_scope` and the review budget's auto-accept keys, so a tented caller could hollow the reviews that stand between its filed tasks and code landing in the sandbox's untented prime."
    fix: "In D4, add a bullet refusing a `--set` or `--unset` of a key, or a dotted path under one, that its module's `ConfigSpec` classifies `configengine.CategoryGuard`, with the same way forward, and extend D4's Rationale by one clause: a Guard key hollows the guard or review between a filed task's code and the sandbox's prime. Add a Guard key row to the tier 0 admission criterion. If the writer keeps Guard keys writable, D4 must instead state what each lets through and what bounds it."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:137
    summary: "D6 says an `os.Root` makes `a .. step or a link out of it` fail, which is false as worded and unpinned: `go doc os.Root` says a `..` component is allowed while it stays inside the root and only a name that references a location outside fails, and the smoke criterion pins a `..` path but no symbolic link pointing out of a root."
    fix: "In D6, replace the clause with: a path that resolves outside the root, through `..` or a symbolic link, fails, as the `os.Root` documentation states (Go 1.24 and later; `go.mod` requires 1.26). In the tier 2 smoke criterion, add that a `records` read of a symbolic link in a sandbox task's `_lym/` pointing outside the root is refused."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:142
    summary: "D6's second root, `.lym/` of the code worktree, is a link to the records worktree's `.lym/`, which beside logs, shuttle and shed state holds `reed.json` (the sandbox reed's socket path, strand guids, launch commands and a token hash) and shuttle `login-held.json`; D6's Bound names neither, so what the row lets a tented caller read is not stated."
    fix: "In D6's Bound, either narrow the `.lym/` root to the subdirectories a run's findings and logs live in, `logs/`, `shed/`, `loom/` and `shuttle/`, refusing `reed.json` and every other top-level file; or state that the row also prints `reed.json` and `login-held.json` and why that is harmless, such as the tent check refusing any reach to a reed socket. Also say the code worktree's `.lym` is a link to `<task>-weft/.lym`, which `os.OpenRoot` resolves when it opens the root."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:149
    summary: "D7's claim that nothing names the caller's hub, worktree or code store does not hold: the strand name it sets carries the caller hub's shortname, and only `LYM_` variables are removed, so every other variable the daemon inherited from the caller's hub, such as those its `env` module exports, reaches the child."
    fix: "In D7, replace the clause with: the child's environment names the caller only through its strand name, which carries the caller hub's shortname; every variable other than `LYM_` ones that the daemon holds passes to the child, the caller hub's `env` exports included. If the writer wants those exports kept out, D7 instead builds the child's environment from the sandbox's own `env` module."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:30
    summary: "D1 says that outside a tent `lym sandbox` judges the request with the same admission as the host, but D2's admission places the caller by kernel credentials and pane identity in the daemon, while the untented CLI has only its environment's strand name."
    fix: "In D1, replace the sentence with: outside a tent it judges the request with the same table and key rules, taking the caller from its environment's strand name as today's guards do, which is no boundary there, and runs the same runner itself."
---

The record answers the focus questions well on D4 and D5's facts, D2's placement and the shape of the acceptance criteria.
Its defects cluster where a tented caller's text or name reaches the host child: the slug, a payload starting with `-`, the strand name's reach into processes the child leaves behind, and one admitted row the child always refuses.

### [BLOCKING] `drift defer` row is refused by the child's own caller check

**Location:** `_lym/discussion/decision-record.md:81` (D3 Writes), with D7.
**Issue:** `callerBy` passes `LYM_STRAND_NAME` to `checkParentCaller`, which admits only an empty name, an orch on the run's chain or the run's parent (`internal/driftcli/amend.go:111-150`, `internal/driftcli/doc.go:43-50`).
`driftcli` holds no sandbox permit; commit `e1fe472e8` added one to tender alone.
D7 sets the placed caller's task strand name, so every brokered `drift defer` fails, and no acceptance criterion drives the row.
Raised by all four lenses; kept once.

### [BLOCKING] The slug is unbounded caller text that can name another hub's directory

**Location:** `_lym/discussion/decision-record.md:65` (D3), with D2's Bound at line 56 and D6's Bound at line 142.
**Issue:** `lymcwd.NamedWorktree` (`internal/lymcwd/lymcwd.go:97-112`) builds a location from any name and "needs neither the worktree nor its records sibling to exist".
D3's "slug with no worktree" refusal names no mechanism, and D2 does not list the slug as caller text.
A slug with path steps that names an existing directory would place D7's untented child, and D6's roots, outside the sandbox hub.

### [MEDIUM] `loom resume`'s detached driver inherits the caller's strand name

**Location:** `_lym/discussion/decision-record.md:87` (D3), with D7 at line 149.
**Issue:** `spawnDetachedDrive` (`internal/loomcli/drivewiring.go:505-531`) sets no `Env`, so the sandbox run's driver inherits D7's `LYM_STRAND_NAME` for its whole life.
`hubevents` stamps its events with the foreign caller, and `CodeRunConfinement` looks up its account by that name (`internal/shuttleengine/tenter.go:75-77`).
D3's "through the sandbox's own reed" is also wrong for the Go driver.

### [MEDIUM] A payload opening with `-` bypasses D3's flag table

**Location:** `_lym/discussion/decision-record.md:56` (D2 Bound).
**Issue:** the payload is put into argv with no `--` before it, so cobra parses one that opens with `-` as a flag.
`lym board`'s hidden persistent `--board-path` (`internal/boardcli/cli.go:147-148`) is one flag it could reach.

### [MEDIUM] Guard-category keys stay writable with no bound

**Location:** `_lym/discussion/decision-record.md:104` (D4).
**Issue:** `configengine.CategoryGuard` is "a key that switches off or hollows a guard, a review or an approval gate" (`internal/configengine/layers.go`).
Guard keys exist in `shuttle`, `codex`, `fabric`, `darn`, `claude` and the review budget (`internal/shuttleengine/config.go:159`, `internal/fabricengine/config.go:161`, `internal/darnengine/config.go:82`, `internal/shuttleengine/codexengine/config.go:87`, `internal/reviewbudget/reviewbudget.go:43`).
D4 neither refuses them nor states what they let through.

### [MEDIUM] D6's `os.Root` fact is misstated and unpinned

**Location:** `_lym/discussion/decision-record.md:137` (D6).
**Issue:** `os.Root` allows a `..` component that stays inside the root, and the record cites no source.
The smoke criterion covers a `..` path but not a link pointing out of a root.

### [LOW] D6's `.lym/` root exposes more than its Bound names

**Location:** `_lym/discussion/decision-record.md:142` (D6 Bound).
**Issue:** this worktree's `.lym` is a link to `loomyard-tenter-grants-lyt-weft/.lym`, which holds `reed.json`, with keys `socket`, `tokenSha256` and `strands[].guid`, `cmd`, `paneId`, and `shuttle/<run>/login-held.json`.
A sandbox task's `.lym` has the same layout, and D6 would print these files to a tented caller without saying so.

### [LOW] D7 says nothing names the caller's hub

**Location:** `_lym/discussion/decision-record.md:149` (D7).
**Issue:** the strand name carries the caller hub's shortname (`sandboxhub.Permits` parses it), and non-`LYM_` variables of the daemon pass through.

### [LOW] D1's untented admission is not the host's

**Location:** `_lym/discussion/decision-record.md:30` (D1).
**Issue:** placement by kernel credentials and pane exists only in the daemon (`internal/strandbroker/place.go:15-39`); the untented CLI reads the environment's strand name.

## Focus answers

- D7 and D2: the strand-name variable is `LYM_STRAND_NAME` (`agentname.StrandNameEnv`), and the config, board and tender guards read it through `os.Getenv`, so they see the caller.
  The tier 2 smoke criterion's `board upsert` landing on the sandbox board pins that for the board's task-creation permit.
  The variable also reaches `drift defer`'s caller check, which refuses it (F1), and the detached driver (F3).
  D7's Bound is breakable through the payload (F4) and the slug (F2).
- D6: see F2, F6 and F7.
  The two roots stop a `..` escape, provided the slug is bounded.
  They do not keep shuttle, shed or reed state out of reach: `.lym/` holds exactly that.
- D4 and D5: the facts are recorded with their sources.
  `shuttle.tenting` is `CategoryConfinement` and a bool; `TentingState` resolves on, off or n/a from the switch and `tenting.KernelEnforces` (`internal/shuttleengine/tentingstate.go`); and `coveringCategory` already gives a path its key's category.
  D5's exception is bounded to one `--set` of `shuttle.tenting` to on, with a tier 0 row.
  The gap is the Guard category (F5).
- Acceptance criteria: D1 to D7 each appear as a whole word in a bullet.
  The tier 0 admission table is one broad test.
  `TestDecide` is named without a tier, but it is an existing tier 0 test, so nothing is left to infer.
  D7's keep-warm failure and the daemon-stop handling of children have no check of their own.
  Under the rubric's rule on single-case tests, that is not a defect: neither case broke before or guards data or run state.
- Relocation: no relocation finding.
  The Rationale paragraphs are what the spec's Decisions section carries.
  The two Auto-mode assumptions are short and carry a premise the plan writer needs.
  No paragraph in the record is deliberation narrative.
