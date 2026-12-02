## Goal

A machine-wide Claude account registry, lym claude login and run, and one desktop launcher per registered account

Takes: today's per-hub claude.registered_accounts and the retired accounts list, internal/state, internal/lock and internal/fslink, and the hand-opened launch in claudeengine's command.go
Delivers: D2 whole: the registry record in its own directory under the per-user lym state directory, named by lymdirs; its one-time seed from the ~/.claude-account<n> directories; lym claude account register <n>, creating a missing directory and linking only absent shared entries, and unregister; claude.registered_accounts with its thresholds joins the retired account keys, the retired accounts migration writes the registry, a default row or record reads as none; the threshold check of today's auto pick goes, since its thresholds retire (D9's removal of the threshold check). D4 for a number: lym claude login <n> and lym claude run <n> in the operator's terminal, the chooser over the registered numbers and its non-terminal refusal, the child logged and waited on; account-letters adds the letter form. D5 whole: lym-account-<n> launchers beside the hub launchers, added by register and removed by unregister, kept equal to the registry by lym machine start, whose gone-hub removal matches only hub launchers
Exports: the account capability's registry methods on shuttleengine.AccountKeeper: register, unregister, and the registered numbers each with its directory and whether it holds a login; the operator launch, which account-usage-ledger gives its status line with kind operator

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 850 changed lines)
- internal/claudecli (about 400 changed lines)
- internal/lymdirs (about 30 changed lines)
- internal/shuttleengine (about 100 changed lines)
- internal/shuttleengines (about 20 changed lines)
- internal/desktoplauncher (about 220 changed lines)
- internal/machinecli (about 100 changed lines)

## Decisions

### D2 — The machine's accounts are a machine-wide registry with register and unregister verbs

**Decision:** The registered account numbers live in one machine-wide record under the per-user lym state directory,
in its own directory there, a sibling of the hubs directory, named by `internal/lymdirs`, and written under its lock through `internal/state`.
`lym claude account register <n>` adds `n` and its desktop launcher (D5).
When `~/.claude-account<n>` is absent it creates it and links `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude` through `internal/fslink`,
each only when absent, never replacing an entry.
It refuses a number whose directory resolves to `~/.claude`.
`lym claude account unregister <n>` removes `n` and its launcher and leaves the directory and its login untouched.
A machine with no registry record seeds it once from the `~/.claude-account<n>` directories present, skipping a directory that resolves to `~/.claude`, as register refuses it;
a record holding no number is a present record and seeds nothing.
claude.registered_accounts, its per-window thresholds included, retires: it joins the retired account keys, which the machine layer still admits, reads as absent and warns of with the unset command.
The load-time migration of the older retired `accounts` list writes the machine-wide registry instead of claude.registered_accounts, and seeds no per-hub usage.
An account file row or a usage record that names `default` reads as no row or no record.

**Rationale:** An account is the machine's, not a hub's, so a per-hub machine layer cannot register it once for every hub; the hub registry is the precedent for machine-wide state.
This departs from the entry's Idea, which kept claude.registered_accounts under the letter map: that key is per hub, and the launchers and readings it would govern are per machine.
Seeding from the directories keeps every machine that already has account directories working without a step.

### D4 — `lym claude login` and `lym claude run` start Claude on one account in the operator's terminal

**Decision:** `lym claude login [<letter>|<n>]` starts Claude in the foreground of the operator's terminal with that account's CLAUDE_CONFIG_DIR exported, so the operator types `/login`; lym types nothing.
It skips the login check D3 applies to a launch, since a first login is its purpose.
`lym claude run [<letter>|<n>]` does the same for an operator's own session, keeping the login check and passing the words after `--` to `claude`.
A letter needs a hub and is resolved through D3; a number needs only the registry.
Given no account, either verb lists the registered accounts, each with its number, the letters this hub maps to it when run in a hub, and whether it holds a login, and reads the choice from the terminal;
on a standard input that is no terminal it refuses, naming the forms that pass an account.
The child is logged through `internal/logger` and waited on, as PATTERN-child-processes asks; it is the operator's own interactive session, never an agent lym drives, so it never takes a print flag and needs no reed pane.

**Rationale:** The operator asked for one simple login step per account about once a month, with no command line needed (D5).

### D5 — One desktop launcher per registered account

**Decision:** `internal/desktoplauncher` writes `lym-account-<n>` beside the hub launchers, in the same form per platform as `lym-hub-<shortname>`, opening a terminal that runs `lym claude login <n>`.
Registering an account adds its launcher and unregistering removes it.
`lym machine start` keeps the launchers equal to the registry: it adds a missing one and removes one whose number the registry lacks; its removal of gone hub launchers matches only hub launchers.
The launchers are machine-wide and never depend on which hubs the machine owns.

**Rationale:** The operator wants a login to need no command line, and an account is the machine's.

### Added after Discussion (parent, 2026-12-02): Lettered accounts wait for config-version-skew

Decision: This motif is not ordered after config-version-skew, since it lands no code. When raddle splits the Sketch, every part that writes a letter to a board entry or beam.yaml depends on config-version-skew while that task is not landed, so no older build on another machine meets a lettered account it refuses. The Open risks line on it goes.

Rationale: config-version-skew is a draft task the operator has not released; ordering a design-only run after it would stall the design, while ordering the code parts after it closes the gap where it arises.

### Added after Discussion (arbiter, 2026-12-02): F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes

Decision: This design run is not ordered after config-version-skew (T7). When the Sketch is split into code parts, every part that writes a letter to a board entry's account field or to a beam.yaml (D1's walk and value rename) depends on config-version-skew while that task has not landed, so no older build on another machine meets a lettered account it refuses. As the entry 'Lettered accounts wait for config-version-skew' already states, delete the Open risks bullet that begins 'D1's walk writes letters that an older build on another machine refuses until it updates' in full, with no replacement line.

Rationale: config-version-skew is a draft task the operator has not released, and this run lands no code, so ordering the design after it would stall the design; ordering the code parts that write letters after it closes the gap where it arises. Recording the deletion as a named edit lets the next round's fixer remove the stale bullet without asking again.

## Constraints

- PATTERN-config-layers: every new key goes through `configengine` and is classified in its module's `ConfigSpec`; claude.account_numbers and the pacing keys are Machine keys, and claude.account_letters is refused in the worktree layer.
  The value rename of D1 runs in `hubreconcile`'s walk on every walk, its value-rename step extended to each board entry's `account` field,
  never in a machine file, which no reconcile touches.
- PATTERN-config-layers: beam.task_account is read only through `dobbyengine`'s one lookup, and the hub's default beam.yaml takes it no more than it takes account.
- PATTERN-lym-files: the machine-wide registry, usage store, session ledger and sample log are named only by `internal/lymdirs` under the per-user lym state directory; their locks come from `internal/lock`.
- PATTERN-tolerant-records: the registry, ledger, sample log and usage records are Go-written JSON read through `internal/state`, never refusing an unknown key.
- PATTERN-shuttle-provider-seam: the forecast, pick, ledger and admission live in `internal/shuttleengine/claudeengine`; dobby, batten and board reach them only through `shuttleengine`'s account capability.
  The registry, the launched-account record and the usage store reach `lym machine start`, `orchcli` and the overview only through that capability.
- PATTERN-child-processes: D4's `claude` child is logged and waited on.
- PATTERN-daemon-wakeups: a task waiting for account room is re-checked on dobby's own pass and adds no wait loop.
- PATTERN-refusal-way-forward: every new refusal names its way forward.

## Auto-mode assumptions

- The pacing target's default, 85% (D8), is the middle of the operator's 80–90%.
- A letter absent from the machine's map maps to its position (D3).
- The minimum active time's default, 15 minutes (D8), is a quarter of the rate span's default.
- Register creates a missing account directory and its links (D2).

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 3: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-3-review.md; fixer report: _lym/reviews/code/round-3-fixer-report.md.
  - register-refuses-shared-file-link-on-native-windows (class consistency, severity MEDIUM, open in rounds 2, 3)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier0: the registry seeds from the `~/.claude-account<n>` directories present when absent, skipping one that resolves to `~/.claude`, and not when present and empty; register adds a number, creates a missing directory, links only the absent shared entries and refuses a directory resolving to `~/.claude`; unregister removes the number and leaves the directory; a machine file holding claude.registered_accounts loads it as absent with the retired-key warning (D2).
- tier1: `lym claude login` exports the account's directory for the child on an account with no login, `lym claude run` refuses one, and with no account given on a non-terminal standard input both refuse naming the forms that pass one (D4).
- tier0: register writes `lym-account-<n>` in each platform's form running `lym claude login <n>`, unregister removes it, and the machine-start reconcile adds a missing one, removes an unregistered one and leaves hub launchers alone (D5).
