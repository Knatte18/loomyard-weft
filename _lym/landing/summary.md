# The orch sets and lifts parked on the operator's word

The board refused an orch session a park the operator had asked for:
"only the operator parks an entry or lifts a park".
The operator then had to type the board writes by hand, though the decision was made in chat and the orch is the session that writes the board.

## What changes

- `checkParkChanges` in `internal/boardengine/park.go` now passes the operator (no strand name) and any orch thread, `orch` or a numbered or beam orch role.
  It still refuses every other session: a run's agent, the triage agent, the intake agent and the dobby.
  The refusal text names the orch's route: "only the operator, or an orch on the operator's word, parks an entry or lifts a park".
- The release guard is unchanged: no write releases a task under a park, whoever writes it.
  A park an orch sets therefore holds against the orch's own later releases, and the full-autonomy release pass still skips a parked entry.
  Only the refusal's way-forward text changed, to say the park is lifted on the operator's word alone.
- The orch role contract (`contracts/orchrole/orch-role.md`) tells the orch to write a park or its lift with `lym board upsert`,
  on a run-held entry too, with a reason naming the operator and the date, and never without the operator's word.
  `role-autonomy.md` and the board skill say the same.
- Doc comments in `boardengine` and `boardcli` now name the orch beside the operator.

## Design decisions

- The orch's limit is a rule in its texts and the refusal message, not a board check.
  The board cannot tell an orch writing on the operator's word from one writing on its own, so it trusts the orch strand as it does for every other board field.
- A park stays a field, not a scope change, so a run-held entry takes it, as before.

## Tests

`TestParkGuards` in `internal/boardengine/park_test.go` now pins the orch, a numbered orch and a beam's orch parking and lifting,
and the same writes refused for a run agent, which also keeps its rows for editing, merging into and pruning a parked entry.

## To check by hand

- No end-to-end run of an orch parking an entry through `lym board upsert` was made; the guard is covered by the unit test only.

## Merge danger

**Door:** two-way
**Blast radius:** board
