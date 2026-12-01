## Goal

Per-task settings inherited up the board's project chain, with a plain project's run_settings

Takes: entry-account-field's Task.Account; account-rows-at-launch's beam.account key, LookupAccount and EngineWorktree fill; hubgeom.TaskSettingChain (tasksetting.go) and its callers in hubgeom, battencli, beamcli, loomcli and reedcli; dobbyengine.LookupPlanAhead's run_settings read and its caller battencli/dobbyreads.go; boardengine's checkProjectFields, which refuses run_settings on a project today; dobby-tick-judges-all-runs' one board read per tick.
Delivers: D2 whole: TaskSettingChain built from the board's project links, nearest first: the entry, its project and up to the root, then P0; a task's worktree files on this machine first for every per-task key but beam.account, then the entry's run_settings beam.<key> or its account field for beam.account; a beam, open or done, read from its worktree files when on this machine and passed over otherwise, never from its entry; for beam.account a beam absent on this machine stops resolution with an error naming the beam and the ways forward where a value is applied (worktree creation and a launch), while a read-only engine build and --text show it unresolved and go on; P0 from the prime's files; the template when no place sets it; a slug the board lacks keeps the ParentOf walk; a project-link loop ends at P0; a moved task reads its new project's chain while ParentOf keeps its landing parent; LookupPlanAhead loses its run_settings read; one board read per chain, never per key; a plain project's run_settings take only beamsetting.TaskKeys' keys and refuse any other naming them; checkTaskSetting wherever read. The PATTERN change of PATTERN-config-layers, and D12's clause that its background describes the project chain and drops 'No board field carries a per-task beam setting'.
Exports: The board-chain TaskSettingChain and its resolved source place, which account-at-worktree-create resolves through and account-board-column-docs renders in --text.

## Scope

The part changes these packages:

- internal/hubgeom (about 450 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/battencli (about 20 changed lines)
- internal/boardengine (about 100 changed lines)
- internal/boardcli (about 160 changed lines)
- pattern (about 40 changed lines)

## Decisions

### D2 — One lookup up the board's project chain

Decision:
`hubgeom.TaskSettingChain` builds the chain from the board's project links instead of from `hubgeom.ParentOf`.
The chain is a list of places, nearest first:
the entry itself, then its project, then that project's project, up to the root, and then P0, the prime.
A place is read as follows:

- A task with a worktree on this machine reads that worktree's own files first, as today through `configengine.TopLevelValue`, for every per-task key but `beam.account`.
- A task, note or plain project then reads its entry's own values: `run_settings` `beam.<key>` for a per-task beam key, the `account` field for `beam.account`.
- A beam, open or done, reads its worktree's own files when the worktree is on this machine, and is passed over otherwise; its entry's values are never read.
  For `beam.account` alone, a beam whose worktree is not on this machine stops the resolution with an error naming the beam,
  whose way forward is to set `account` on the task's own entry or to make the beam's worktree on this machine.
  The stop applies where a value is applied, at worktree creation and at a launch;
  a read-only engine build (D7) and D11's `--text` show the value as unresolved, naming the beam, and go on.
- P0 reads the prime's worktree files.
- The template decides when no place sets the key.

A slug the board does not hold, such as an adopted worktree with no entry, keeps today's walk through `hubgeom.ParentOf`.
A loop among project links ends the walk at P0.
A task moved to another project after its worktree exists reads its settings from the new project's chain, while `hubgeom.ParentOf` still lands it on its recorded parent.
`dobbyengine.LookupPlanAhead` loses its separate `run_settings` read, since the task's entry is now the chain's first place.
The chain is built from one read of the board per chain, never one per key.
A plain project's entry may now carry `run_settings`, holding only the per-task beam keys that `beamsetting.TaskKeys` names;
any other module or key on a project is refused, naming the per-task keys.
Every per-task key keeps its values and its check, `checkTaskSetting`, wherever the value is read from.

Rationale: the operator's decision makes the project tree the one inheritance;
today's worktree chain is the part of it whose projects have worktrees, so callers keep one lookup and one chain builder.

### Added after Discussion (parent, 2026-12-01): Accounts are registered per hub

Decision: The accounts a hub may use are the numbers registered for that hub, in its claude.accounts on the machine layer. auto picks only among the hub's registered accounts, all of them. An entry naming a number the hub has not registered is refused at the board write where the hub is known, and at worktree creation at the latest; it never runs under that account.

Rationale: Operator: on one machine some hubs may use only the team account, account 1, and must have no way to reach account 2, while other hubs register both.

### Added after Discussion (parent, 2026-12-01): Every session shows the account line

Decision: Every Claude session lym launches gets the account status line, whatever account it runs under: a session on default shows 'default: [5h: x%] [7d: y%]' too, also in a hub that registers no accounts at all, and its usage reading is recorded as default's.

Rationale: Operator: the line must always show. Today lym adds it only for a session on a registered account, so a hub with no claude.accounts shows nothing.

### Added after Discussion (parent, 2026-12-01): Old account keys read as absent with a warning

Decision: After this lands, a machine file that still holds the retired claude keys (the old accounts list with names and weights, account_pins) does not refuse a Claude launch: the claude engine reads those keys as absent, launches as if no account were set beyond what the new keys give, and logs a warning naming the exact lym config claude --layer machine --unset command for the retired keys that file holds. Settles F16.

Rationale: A refused launch on every machine until the operator rewrites each machine file would stop the orchs and every run right after a deploy, on Neve and on other machines alike; a warning keeps lym running and still names the way forward.

### Added after Discussion (parent, 2026-12-01): A worktree's account is machine-local and resolved anew on takeover

Decision: Which account runs a worktree is machine-local state and never travels with the hub. When a machine takes a worktree over, it resolves the account again from the entry's value on that machine: auto picks anew among that machine's registered accounts, and a fixed number resolves through that machine's registration of the number. Whether a number names the same login on every machine is out of this task's scope.

Rationale: Operator: the account that runs a worktree belongs to the machine; a worktree started on auto is picked by auto again on the machine that takes it over. How a number on the board maps across machines is not decided yet and is filed as a note.

## Constraints

- `PATTERN-config-layers`: per-task settings are read only through `dobbyengine`'s one lookup; D2 changes the chain it walks, and its `## PATTERN changes` bullet records that.
  The rule "No board field carries a per-task beam setting" is replaced by D1 and D2.
- `PATTERN-config-layers`: the machine layer is never reconciled, so D4's retired keys stay until the operator's `--unset`, and until then they read as absent with a warning.
- `PATTERN-tolerant-records`: the entry record and the account file keep unknown keys; D5's rows take a new key rather than changing the type of `worktrees`.
- `PATTERN-refusal-way-forward`: every refusal D1, D2, D5, D6 and D10 add names its way forward, and a test reaches it;
  that includes the refusal of a number the hub has not registered, in D1's `upsert` and `promote --account`, D5's resolution and D10's `set`, each naming `lym config claude --layer machine`.
- `PATTERN-owner-machine`: a run and its worktree live on the entry's owner machine, so the numbers a run resolves are that machine's.
- `PATTERN-shuttle-provider-seam`: Claude specifics, the directories, `CLAUDE_CONFIG_DIR` and the status line, stay under `internal/shuttleengine/claudeengine`; D9's wait in a run lives in `shuttleengine`'s run loop behind the engine's switch answer.

## Auto-mode assumptions

- D1: a top-level field, with `run_settings` refusing `beam.account`.
- D4: the map from number to windows takes the new key `registered_accounts`, so the old `accounts` can be a retired key.
- D5 and D6: a task resolves once, at creation; orch and beam sessions resolve at each launch.
- D7: the status line records `default` too.
- D11: the README shows own values only.

## Open risks

## Acceptance criteria

- D2: a `tier1` `hubgeom` test pins the chain for a task under a plain project under a beam under P0, a done beam, a slug the board lacks, and a project loop, and for a beam absent on this machine the pass-over for `beam.autonomy` and the refusal naming the beam for `beam.account`.
- D2: a `tier0` `dobbyengine` test pins that a plain project's `run_settings` `beam.autonomy` reaches its member task, that a nearer place wins, that a task's worktree file wins over its entry for `beam.autonomy`, that `beam.plan_ahead` on an entry is read with no worktree, and that a task moved to another plain project reads that project's value.
- D2: a `tier0` `boardcli` test pins that a plain project's `run_settings` takes a per-task beam key and refuses any other key.
- Review: D2: `pattern/PATTERN-config-layers.md`'s per-task section describes the project chain and drops "No board field carries a per-task beam setting".

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.
