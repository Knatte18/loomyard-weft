# Triage a lone note on the line that lists it: task or proposal

Triage used to bundle a covered note only in a group of two or more, or when the line listed it as due.
A lone note listed before it was `beam.triage_wait_h` old therefore waited for a later line to list it as due.
The batch window already gives notes filed close together a chance to share a line,
so the second wait bought little bundling and delayed small fixes.

Now each package group on a `[dobby triage]` line is handled on that line, a group of one included,
bar the notes that stay notes, such as one whose work is too wide for a `darn` task:

- At `full`, the group becomes one draft task, with profile `light` for a lone note and `solid` for a bundle.
  A note that needs a Discussion still becomes a `motif` task of its own.
- Below `full`, the orch proposes the group to the operator, so a lone note is proposed too.

The change covers the orch's triage role text, the triage agent and autonomy stencils,
the triage line and the triage agent's write rules in `internal/dobbyengine`, the docs and the README.

## Design decisions

- `beam.triage_wait_h` keeps its name and default and no longer holds back a listed note.
  It still sets when a covered note that is still a note comes back:
  a triage line lists it as due, and a sweep line takes it.
- The triage agent leaves a note that carries `depends_on` out of every group and reports it `waits`.
  A board refusal over `depends_on` is no longer named beside the parked-note refusal as its own case to escalate.
## To check by hand

- `README.md` and `docs/overview.md`: check that neither claims every group becomes a task at every autonomy level.
  Below `full` a group becomes a proposal.
- `contracts/stencils/beam/beam-template-triage-agent.md`: check that a lone note carrying `depends_on`
  is not escalated again on every line that lists it.
- `contracts/orchrole/role-triage.md` and `triageLine` in `internal/dobbyengine/triage.go`:
  check that a lone note gets a proposal below `full`.

## Merge danger

**Door:** two-way
**Blast radius:** triage
