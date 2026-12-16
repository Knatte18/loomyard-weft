# Support log: Let a tented agent drive its sandbox hubs through lym verbs

## Interview

### Turn 1 — exploration (autonomous, no operator)

Four explore subagents answered: how `internal/sandboxhub` judges sandbox access, how the strand broker works,
how a lym verb picks its hub, and what a tented session's grants hold.
Findings the design rests on:

- `sandboxhub.Permits` judges from the strand name an environment variable carries, so today it guards a mistaken write, not a determined agent.
- The broker serves five typed requests, places the caller by kernel credentials and pane identity, and carries no argv; `start` spawns `lym loom broker-run` detached.
- No lym verb takes a target-hub selector; every verb acts on its cwd's hub.
- The shipped agent policy grants no file path of another hub.
- `CategoryExecutable` and `CategorySourcedFile` keys exist across modules; a task session's `run_settings` change is refused on every board.
- `shuttle` is a per-worktree module whose `tenting` key is `CategoryConfinement`.

### Turn 2 — design picks (autonomous)

Every question was settled by self-pick; see the question ledger.

### Turn 3 — lens review

Six forks returned reports; none was missing.

- bound-breaker, BLOCKING, `env.vars` runs code in the sandbox's untented processes: fixed, D4 refuses the `env` module and D3 admits only `--layer default`.
- bound-breaker, nested key path under a classified key: fixed, D4 gives a path its key's category.
- bound-breaker, existing-paths and board-scope, tenting switch vs enforced state, n/a and T9's `shim`: fixed, D5 reads the shuttle engine's tenting state and D4 ranks Confinement values.
- bound-breaker, D2 claimed no file name while `records` takes a path: fixed, D2 names the path as caller text.
- bound-breaker, every hub's creel socket is reachable: fixed, D2 states placement refuses at another daemon, and the Constraint is reworded.
- bound-breaker, daemon restart while a child runs: fixed, D7 has the daemon end and wait on live children.
- interactions, D5's exception had no exact form: fixed, only one `--set` of tenting to on is admitted, with a criterion row.
- interactions and walkthrough, false fact on per-worktree default-layer writes: fixed, the Constraint now says every default and machine write passes `hubWriteRefusal`.
- interactions and existing-paths, `board promote --account` always refused: fixed, dropped; `--recipe` kept, judged by the child's guard.
- interactions and walkthrough, `--layer worktree` in the prime: fixed, D3 admits `--layer default` only.
- walkthrough, logs live in `.lym/`: fixed, D6 reads `.lym/` of the code worktree too.
- walkthrough, a slug with no worktree: fixed, D3 refuses it before running.
- walkthrough and existing-paths, child inherits the daemon's whole environment: fixed, D7 removes every `LYM_` variable.
- walkthrough, `loom resume` relaunch path: fixed, D3 states it runs through the sandbox's reed under its tent policy.
- existing-paths, live sessions stay untented until restarted: fixed, D5's bound states the window.
- board-scope, starting runs when the dobby is down: partly fixed, D3 names the release row; `beam start` stays out, as Q4 picked.
- board-scope, the agent policy's list of host exits: fixed, a Review criterion on the `grants.yaml` header.
- board-scope and leanness, Open risks held no parent question: fixed, emptied.
- leanness, Constraints restating PATTERN entries: fixed, cut bar `PATTERN-strand-broker`.
- leanness, Scope Out restated the bounds: fixed, Scope points at D3's bound.
- leanness, process narrative in Auto-mode assumptions: fixed, cut.
- leanness, Notes bullets restating D2 and D7: fixed, cut.
- leanness, the untented-prime exposure as an unbound Constraint: fixed, moved into D3's bound.
- leanness, the dobby-release claim was unchecked: fixed, D3 names `board set-status` with a null status, whose help says it releases a task.

## Rejected alternatives

- **A generic `lym` forward in the broker, carrying argv.** Breaks `PATTERN-strand-broker`'s no-argv rule and admits every verb and flag; a closed table bounds what reaches the host.
- **A global `--hub <shortname>` flag on every verb, forwarded when tented.** Touches every module's resolution and widens every verb's surface; one verb with one table is the smaller edge.
- **A read-only grant of the sandbox's files in the agent policy.** The entry rules out any file grant; reads go through `board get`, `config --print` and the `records` row instead.
- **Admitting `lym beam start|stop`.** Starts the sandbox's untented orch from a tented caller; left to the operator and the sandbox's orch.
- **Key rules in `configcli` for every sandbox-owner write.** Would also bind the untented `env -C` route, which this task leaves as it is; the table's admission holds them for the `lym sandbox` route on both sides of the tent.
- **Writes admitted on an untented sandbox.** A task there runs unconfined, an exit from the caller's tent.
- **Judging `env.vars` per variable name.** An open list of names that run code (`GIT_SSH_COMMAND`, `BASH_ENV`, `LD_PRELOAD` and more) cannot be closed; the module is refused whole.
- **Admitting `--layer machine`.** It sets machine facts no sandbox drive needs, and widens what D4 must judge.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 Mechanism: new typed broker request `sandbox` and verb `lym sandbox`, vs a forwarded argv, vs a `--hub` flag. Auto-pick: typed request with a closed table (D1, D2); it keeps the broker's no-argv rule.
- Q2 Same verb outside a tent? Auto-pick: yes, same admission and runner run locally (D1), so one spelling serves every hub.
- Q3 Which verbs? Auto-pick: the entry's list made concrete as D3's table; file flags refused, `--layer default` only.
- Q4 `beam start|stop`? Auto-pick: left out; it starts an untented orch.
- Q5 Which keys refused? Auto-pick: `creel`, `env`, Executable and Sourced file keys and paths under them, and lowering or unsetting a Confinement key (D4).
- Q6 Writes to an untented sandbox? Auto-pick: refused unless the shuttle engine's tenting state is on, bar one write turning tenting on (D5).
- Q7 How are records read? Auto-pick: an in-process `records` row over the task's records `_lym/` and code worktree `.lym/`, through `os.Root` (D6).
- Q8 How does the host run a row? Auto-pick: a synchronous `selfexec.LymBinary` child with the caller's strand name and no other `LYM_` variable, outputs capped at 8 MiB (D7).
- Q9 Glossary: the term sandbox hub also names a hardener run's throwaway hubs (`lym harden sandbox`). Auto-pick: no glossary line in this task; the verb names `creel.sandbox_hubs` in its help.
