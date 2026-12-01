## Goal

Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs

Per-task settings up the board's project chain (D2):

Takes: claude-numbered-accounts' Task.Account; account-rows-at-launch's beam.account key, LookupAccount and EngineWorktree fill; hubgeom.TaskSettingChain (tasksetting.go) and its callers in hubgeom, battencli, beamcli, loomcli and reedcli; dobbyengine.LookupPlanAhead's run_settings read and its caller battencli/dobbyreads.go; boardengine's checkProjectFields, which refuses run_settings on a project today; dobby-tick-judges-all-runs' one board read per tick.
Delivers: D2 whole: TaskSettingChain built from the board's project links, nearest first: the entry, its project and up to the root, then P0; a task's worktree files on this machine first for every per-task key but beam.account, then the entry's run_settings beam.<key> or its account field for beam.account; a beam, open or done, read from its worktree files when on this machine and passed over otherwise, never from its entry; for beam.account a beam absent on this machine stops resolution with an error naming the beam and the ways forward where a value is applied (worktree creation and a launch), while a read-only engine build and --text show it unresolved and go on; P0 from the prime's files; the template when no place sets it; a slug the board lacks keeps the ParentOf walk; a project-link loop ends at P0; a moved task reads its new project's chain while ParentOf keeps its landing parent; LookupPlanAhead loses its run_settings read; one board read per chain, never per key; a plain project's run_settings take only beamsetting.TaskKeys' keys and refuse any other naming them; checkTaskSetting wherever read. The PATTERN change of PATTERN-config-layers, and D12's clause that its background describes the project chain and drops 'No board field carries a per-task beam setting'.
Exports: The board-chain TaskSettingChain and its resolved source place, which D5's creation side below resolves through and D11 below renders in --text.

The account row at worktree creation (D5's creation side):

Takes: account-rows-at-launch's row resolution and removal steps; D2's board-chain lookup above, so an entry's own value reaches the row; battencli.PickWorktreeAccount (accountpick.go) and its callers battencli/wire.go and adoptcli/deps.go and foreground.go; the pair teardown's removal (pairteardown/teardown.go removeThrough).
Delivers: D5's creation side: where batten and adopt make a task worktree they resolve beam.account through D2's lookup and write the worktree's row, whatever the number of listed accounts, replacing battencli.PickWorktreeAccount (removed); an unregistered number, a missing directory or login, or a beam.account on an absent beam stops the run's Worktree-Create row with the ways forward instead of a Warn log; a rebuild of an existing pair keeps its row; a new worktree writes a fresh row from the entry's current value over a row its slug still holds; the pair's teardown drops its row. The added entry 'A worktree's account is machine-local and resolved anew on takeover': adopt on the machine that takes a worktree over resolves the entry's value afresh among that machine's registered numbers.
Exports: Nothing other tasks read.

The board's account column and the docs (D11, D12):

Takes: claude-numbered-accounts' Task.Account; D2's board-chain lookup above with its source place; account-rows-at-launch's rows; hubgeom.BeamModes (beammodes.go) and boardengine's README render (render.go) and beam modes; boardcli's --text listing (text.go); docs/reference/claude-accounts.md; the glossary internal/heddleengine/glossary.md.
Delivers: D11 whole: the README's account column with each task's, note's and plain project's own value, the root row's prime value and each beam's own value under BeamModes' rule, a beam absent on the rendering machine showing none; lym board list --text shows D2's resolved value marked inherited when it comes from above, and for a task with a row on this machine the row's account when it differs from the resolved value or the row says auto. D12 but its PATTERN background clause, which D2's part above delivers: docs/reference/claude-accounts.md rewritten for numbered directories, the three values, inheritance up the project chain, the auto pick, the fixed-account wait and the limit rule, naming neither weights nor pins; the README's board fields name account; the glossary gains D12's account line.
Exports: Nothing other tasks read.

## Scope

The task changes these packages:

- internal/hubgeom (about 550 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/battencli (about 240 changed lines)
- internal/boardengine (about 300 changed lines)
- internal/boardcli (about 360 changed lines)
- internal/adoptcli (about 80 changed lines)
- internal/pairteardown (about 100 changed lines)
- internal/heddleengine (about 10 changed lines)
- pattern (about 40 changed lines)
- docs (about 120 changed lines)
- README.md (about 20 changed lines)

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

### D5 — A task worktree takes its account when it is made

Decision:
Where batten and adopt make a task worktree, they resolve `beam.account` for the task through D2's lookup and write the worktree's row in the hub's account file.
The rows live under a new key of that file, `rows` (new), each holding the resolved value, `default`, `<n>` or `auto`, and the account the worktree runs under:
the same for a fixed value, and for `auto` the account D8 picks.
The old `worktrees` map is left as it is and no longer read, so an older build's account file still decodes;
an older build refuses the new `claude.registered_accounts` key in the machine file, since its template lacks it (`internal/configengine/layers.go`, `ValidateMachine`).
A rebuild of an existing pair keeps its row.
The pair's teardown, the path that removes a task worktree, drops its row, since the prune of absent worktrees leaves with the old pick (`internal/shuttleengine/claudeengine/accountkeeper.go`, the prune in `PickAccount`).
Worktree creation for a new worktree, as against a rebuild of an existing pair, writes a fresh row from the entry's current value over any row its slug still holds.
`battencli.PickWorktreeAccount` (removed) is replaced by this step, and it runs whatever the number of listed accounts.
A worktree with no row resolves the same way at its next Claude launch and writes the row, so worktrees made before this change move onto it.
A number the hub's `claude.registered_accounts` does not list stops the resolution with an error naming the ways forward:
move off the number, for a task worktree with D10's `set` and for the prime or a beam with `beam.account` in its `beam.yaml`, or register it with `lym config claude --layer machine`.
Every launch also checks a numbered account its row names against the hub's list;
in the prime and a beam the check reads the row D6's resolution leaves.
A fixed row naming a number the list no longer holds refuses the launch with the same ways forward.
An `auto` row naming a number the list no longer holds re-picks per D8 and rewrites the row.
A number whose directory is missing, or holds no login, stops it with an error naming the directory;
at worktree creation that stops the run's Worktree-Create row, and at a launch it refuses the launch.
D6's launch resolution runs the same checks.
On darwin the login check is the directory's existence, since the login lives in the keychain:
today's `loggedIn` counts every darwin account for that reason, pinned by `internal/shuttleengine/claudeengine/accountpick_test.go`.
No path falls back to `default` or to another number.

Rationale: `auto` must choose when the run spawns, and a fixed value must hold for the worktree's life;
a row written once gives both, and the later-launch fill covers worktrees already on disk.

### D11 — The board shows each entry's account

Decision:
The board's README gains an `account` column holding each task's, note's and plain project's own value,
the root row's prime value and each beam's own value under `hubgeom.BeamModes`'s rule, a beam whose worktree is not on the rendering machine showing none.
`lym board list --text` shows the value D2's lookup resolves for each entry, marked as inherited when it comes from a place above,
and adds, for a task whose worktree on this machine has a row, the account the row runs under whenever it differs from the resolved value or the row says `auto`.

Rationale: the operator asked to see which account a run uses; the committed README holds only values that do not depend on the rendering machine beyond today's beam rule.

### D12 — Docs and the glossary

Decision:
`docs/reference/claude-accounts.md` is rewritten for numbered directories, the values, inheritance, `auto` and the limit rule.
The README's board fields name `account`, and `PATTERN-config-layers`'s background describes the project chain.
The glossary gains this line:

```markdown
- **account**: one Claude login on a machine: `default`, the login in `~/.claude`, or a number `<n>`, the login in `~/.claude-account<n>`; a board entry names one, or `auto`. Never: profile, plan.
```

Rationale: the design adds the term and changes where per-task settings live.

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

- None.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - dobby-tick-board-read-per-run (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D2: a `tier1` `hubgeom` test pins the chain for a task under a plain project under a beam under P0, a done beam, a slug the board lacks, and a project loop, and for a beam absent on this machine the pass-over for `beam.autonomy` and the refusal naming the beam for `beam.account`.
- D2: a `tier0` `dobbyengine` test pins that a plain project's `run_settings` `beam.autonomy` reaches its member task, that a nearer place wins, that a task's worktree file wins over its entry for `beam.autonomy`, that `beam.plan_ahead` on an entry is read with no worktree, and that a task moved to another plain project reads that project's value.
- D2: a `tier0` `boardcli` test pins that a plain project's `run_settings` takes a per-task beam key and refuses any other key.
- Review: D2: `pattern/PATTERN-config-layers.md`'s per-task section describes the project chain and drops "No board field carries a per-task beam setting".
- D5: a `tier1` `battencli` test pins that a task worktree under P0 set to `1` gets a row with value `1` and account `1`, that a missing `~/.claude-account1` stops the creation naming that directory, that an entry naming a number the hub does not list stops the creation naming `lym config claude --layer machine`, that a rebuild keeps its row, and that a new worktree under a slug whose old row survives writes its row from the entry's current value.
- D11: a `tier0` `boardengine` render test pins the README column's own values and root value, and that `--text` marks an inherited value, shows an `auto` row's account, and shows the row's account for a fixed entry changed after its row was written.
- Review: D12: `docs/reference/claude-accounts.md` describes numbered directories, the three values, inheritance up the project chain, the `auto` pick, the fixed-account wait and the limit rule, and mentions neither weights nor pins.
- Review: D12: the glossary carries D12's `account` line, and the README's board fields name `account`.

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.
