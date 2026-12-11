# Agents confined by tenter, one tenter process per agent spawn

## Goal

Run every agent session lym spawns inside tenter, so an agent with bypass permissions reaches only what its tenter area grants.
This record replaces the earlier closed-area record, which built lym's own Landlock ABI 9 area; lym's own Landlock and seccomp code is gone (662f724f2).

## Scope

In:

- lym starts each agent session through a standalone `tenter` binary found on PATH (D1, D2).
- The `lym tenter` mount is removed (D3).

Out:

- tenter's own confinement, config approval and network proxy, built in the tenter repository.
- tenter's config directory in Bolt, the network policy and the `lyt` trial: later entries of the project.
- Building tenter into the lym binary: the note `tenter-in-lym-binary`.

## Decisions

### D1 — tenter is a standalone binary around each agent spawn

lym starts each agent session it spawns through `tenter`, with the agent's worktree as its area.
Only agents run inside tenter; the orch, the dobby and the gates run as today.
Rationale: mounting tenter as `lym tenter` lets lym's root flags and package initialisers reach tenter's processes; a separate binary removes both.

### D2 — No tenter on PATH means no tenter

With no `tenter` on PATH, lym starts the agent as today.
Rationale: the operator wants it simple; a machine without tenter keeps working.

### D3 — The `lym tenter` mount goes

The mount and its section in `pattern/PATTERN-cli-cobra.md` are removed.
Rationale: D1 makes it unused.

## Constraints

- lym never widens tenter's grants; only the operator does, from a host shell.

## Auto-mode assumptions

None.

## Open risks

- tenter's command line for wrapping an agent may change between tenter releases.

## Acceptance criteria

- D1: with `tenter` on PATH, every agent session lym spawns runs under `tenter`, and the orch, the dobby and the gates do not (`tier2`).
- D2: with no `tenter` on PATH, agent sessions start as before (`tier1`).
- D3: `lym tenter` no longer exists (`tier1`).

## PATTERN changes

- `PATTERN-cli-cobra` — changes: drop the `lym tenter` section.

## Notes for the plan writer

None.
