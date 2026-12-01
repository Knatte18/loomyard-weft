## Goal

The board's account column, lym board list --text's resolved account, the accounts doc and the glossary line

Takes: entry-account-field's Task.Account; project-chain-settings' board-chain lookup with its source place; account-rows-at-launch's rows; hubgeom.BeamModes (beammodes.go) and boardengine's README render (render.go) and beam modes; boardcli's --text listing (text.go); docs/reference/claude-accounts.md; the glossary internal/heddleengine/glossary.md.
Delivers: D11 whole: the README's account column with each task's, note's and plain project's own value, the root row's prime value and each beam's own value under BeamModes' rule, a beam absent on the rendering machine showing none; lym board list --text shows D2's resolved value marked inherited when it comes from above, and for a task with a row on this machine the row's account when it differs from the resolved value or the row says auto. D12 but its PATTERN background clause (project-chain-settings): docs/reference/claude-accounts.md rewritten for numbered directories, the three values, inheritance up the project chain, the auto pick, the fixed-account wait and the limit rule, naming neither weights nor pins; the README's board fields name account; the glossary gains D12's account line.
Exports: Nothing other parts read.

## Scope

The part changes these packages:

- internal/boardengine (about 200 changed lines)
- internal/boardcli (about 200 changed lines)
- internal/hubgeom (about 100 changed lines)
- docs (about 120 changed lines)
- README.md (about 20 changed lines)
- internal/heddleengine (about 10 changed lines)

## Decisions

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

## Acceptance criteria

- D11: a `tier0` `boardengine` render test pins the README column's own values and root value, and that `--text` marks an inherited value, shows an `auto` row's account, and shows the row's account for a fixed entry changed after its row was written.
- Review: D12: `docs/reference/claude-accounts.md` describes numbered directories, the three values, inheritance up the project chain, the `auto` pick, the fixed-account wait and the limit rule, and mentions neither weights nor pins.
- Review: D12: the glossary carries D12's `account` line, and the README's board fields name `account`.
