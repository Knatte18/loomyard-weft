## Goal

```markdown
## Why

Once each hub has one agent cache, a hub's first restore with a cold cache fetches every package.
Every request line and header counts against tenter's `session_bytes`.
If a hub's first cold restore sends more than that, tenter refuses it, and the restore fails until the operator raises the budget and approves the copy again on each machine.
On the record's figures that would hold for every TypeScript hub.

## Work

In each sandbox hub (`lyt`, `cs`, `sbone`), start a tented session with an empty agent cache and run the language's restore under a tenter policy with `mode: log`.
Record the sent bytes the log reports against `session_bytes`.
The orch writes the measuring policy into each sandbox hub's `_tenter/`, and the operator approves it with `lym tenter approve` from a host shell on the machine before the run.
Report a table of hub, language, sent bytes and the budget, and a proposed budget for each language whose restore passes the budget.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): No live measurement from this run

Decision: Neither the measuring policy nor its approval exists, and no session outside this run can start a tented restore in lyt, cs or sbone now. The run makes no measurement call. It ends with a stop report that names, per sandbox hub, the measuring policy to write, the restore command to run in a tented session with an empty agent cache, and the lym tenter events --summary call that reads the sent bytes, against session_bytes 1048576 from the lym-agent fixture of tenter v0.16.0.

Rationale: The operator steps (lym tenter approve on the host) and the tented sessions in other hubs are outside this run, and the operator is away until Wednesday.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
