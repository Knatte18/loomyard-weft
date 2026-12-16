```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and existing-code claim in the decision record and tried to build a counterexample for each.

**Claims attacked**
- D1, "reaches only a hub its caller's hub lists": broken by F2 (a slug with path parts) and possibly by F1 (a payload parsed as a flag).
- D2, "a request sent to another hub's daemon is refused there by placement": held. `Place` binds only panes of that hub's own reed server (`internal/strandbroker/place.go:15-37`).
- D2, "a target equal to the caller's own hub refused": held (`internal/sandboxhub/sandboxhub.go:35`).
- D2, "the caller text is the payload, the flag values and the `records` path": broken. The slug is caller text too, and it is unbounded (F2).
- D2 and D7, "the payload reaches the child's argv only under D3's flag table": broken (F1).
- D3, "a row that takes a slug refuses a slug with no worktree": the mechanism is not stated, and `lymcwd.NamedWorktree` checks nothing (F2).
- D3, "the verbs' own guards still run in the child" (Rationale): broken for `drift defer`, which its own guard always refuses (F4).
- D3, "`loom resume` relaunches the driver through the sandbox's own reed": broken. The Go driver is a detached process that inherits the child's environment (F5).
- D3 Constraint, `run_settings`, profile and account changes refused for a task strand: held (`internal/boardcli/runsettings.go` `sessionOf` feeds the board guard).
- D3, the tender rows are admitted by the child's guard: held (`internal/tendercli/cli.go:84-93`).
- D3 and D4, a config write passes `hubWriteRefusal`, which refuses `creel`: held (`internal/configcli/hubwide.go:82-97`).
- D4, "a path under a classified key takes that key's category": held. `coveringCategory` already does this (`internal/configengine/layers.go:262-275`).
- D4, the refused categories bound what a tented caller can weaken: broken for Guard-category keys (F6).
- D5, n/a and off refuse writes, and reads pass: held, consistent with `internal/shuttleengine/tentingstate.go:27-39`.
- D5, the window while live sessions wait to restart: held, since it is stated.
- D6, "a `..` step or a link out of it fails": broken as worded, and the fact is not pinned (F3).
- D6, "a regular file only": held. The Go doc says `os.Root` does not prohibit device or `/proc` files, and the regular-file rule covers that.
- D7, "the strand-name variable makes the child's own sandbox guards see the caller": held for config, board and tender, which read `LYM_STRAND_NAME`. The same variable breaks `drift defer` (F4) and leaks into the detached driver (F5).
- D7, "nothing names the caller's hub": broken (F7).
- D7, "a daemon that stops ends its live sandbox children and waits on them": broken for the grandchild driver that `loom resume` detaches (F5).
- D7, the keep-warm failure that names a read to check before a retry: held, no counterexample.

**Findings**

**F1 — MEDIUM, design.** Location: `decision-record.md` D2 Bound and D7 Bound.
- Summary: the payload goes into the child's argv after the verb path with no `--` before it and no refusal of a leading `-`. Cobra parses a payload such as `--board-path=<path>` as a flag, so it gets past D3's flag table, which screens only the typed flag fields.
- Counterexample: the hidden persistent flag `--board-path` on `lym board` points the child at another board directory, which can be a hub the caller's hub does not list.
- Evidence: `internal/boardcli/cli.go:147-148`.
- Not settled: which row's arity lets such a payload run.
- Fix: the host puts `--` before the positionals, or refuses a payload or slug that opens with `-`.

**F2 — MEDIUM, design.** Location: D2 Bound, D3 slug rule, D6 Bound.
- Summary: the slug is caller text that D2's bound does not list. `lymcwd.NamedWorktree` checks nothing and "needs neither the worktree nor its records sibling to exist".
- Counterexample: a slug such as `../<other-hub>/<worktree>` names a directory that exists. D7 then runs the child there, and D6's `os.Root` opens at another hub's `_lym/` and `.lym/`. That breaks D6's "never … another hub's files".
- Evidence: `internal/lymcwd/lymcwd.go:97-112`.
- Fix: admit only a slug that names one of the sandbox's own worktrees, as fabric lists them.

**F3 — MEDIUM, design (unpinned tool fact).** Location: D6.
- Summary: the claim "a `..` step … fails" is false as worded. `go doc os.Root` says a method fails only "if any component of a file name … references a location outside the root". A `..` that stays inside the root is allowed.
- The record cites no source for the fact. The smoke criterion pins only a `..` path and no link that points out of the root.
- Evidence: `go doc os.Root` output.

**F4 — MEDIUM, design.** Location: D3 (`drift defer` row) with D7.
- Summary: the child's `checkParentCaller` admits only an empty strand name, an orch on the run's beam chain, or the run's resolved parent. D7 sets the caller's task strand name, so every `drift defer` through `lym sandbox` is refused. The row is dead, while D3's Rationale says the child's guards admit it.
- Evidence: `internal/driftcli/amend.go:113-146` and `internal/driftcli/doc.go:43-49`.

**F5 — MEDIUM, design.** Location: D3 (`loom resume` row) and D7 Bound.
- Summary: `spawnDetachedDrive` starts `lym loom drive` with no environment of its own and detaches it. The sandbox run's driver therefore runs for its whole life with `LYM_STRAND_NAME` set to a task strand of another hub.
- Consequences:
  - The driver's strand-name guards and records judge it as the caller. For example, `UpsertTaskWithRecord` refuses a run agent.
  - The driver outlives D7's "a daemon that stops ends its live sandbox children".
  - It is not relaunched "through the sandbox's own reed", as D3 says.
- Evidence: `internal/loomcli/drivewiring.go:507-531` and `internal/boardengine/recordupsert.go:30`.

**F6 — MEDIUM, design (attack surface).** Location: D4.
- Summary: D4 refuses Executable, Sourced file and lowered Confinement keys, plus the `env` and `creel` modules. It leaves Guard-category keys writable. A tented caller can set `shuttle.deny_python=false` on a sandbox, a guard taken down over that sandbox's agents, and D4 states no bound for it.
- Evidence: `internal/shuttleengine/config.go:159`.

**F7 — LOW, consistency.** Location: D7.
- Summary: "nothing names the caller's hub, worktree or code store" does not hold, for two reasons:
  - The strand name D7 sets carries the caller hub's shortname (`agentname.Parse` gives `name.Shortname`; `internal/sandboxhub/sandboxhub.go:34-37`).
  - Only `LYM_` variables are removed, so every other variable the daemon inherited from the caller's hub, such as those its `env` module exports, passes to the child.

**Tool calls**
1. Grepped `boardcli` and `configcli` flag definitions, to find flags a payload could reach. The context held no flag definitions.
2. Ran `go doc os.Root`, to pin how it treats `..` and links. The context held no documentation.
3. Read `lymcwd.go:90-130` for `NamedWorktree`. The manifest had only located it.
4. Grepped `board find`'s arguments, `configcli`'s unset path and `coveringCategory`, to attack D4's path rule. The context lacked their bodies.
5. Read `parseSetFlags` and the shuttle and reed config categories, to check how `--set` values are parsed and which categories exist.

I created no throwaway repository.
