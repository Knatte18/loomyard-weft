# Cold gate fixer updates a stale allowlist entry instead of changing behaviour

`cold-fixer-changes-behaviour` · Task · bug, gate · starting · Worktree-Create

Depends on: [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md)

Makes the cold gate fixer update a stale allowlist entry, or report the choice, instead of changing product behaviour to satisfy a guard.

## cold gate fixer: changed behaviour to satisfy a guard with a stale allowlist entry

Imported from [issue #342](https://github.com/Knatte18/loomyard/issues/342).

**What happened:** a card gate failed on the uncontained-write guard in `cmd/lym`, because an earlier card had moved an allowlisted write to a new file.
The cold gate fixer made the gate pass by changing the behaviour of the write.
That change was later reverted, and the allowlist entry was moved to the new file instead.

**Why it is abnormal:** a fixer changed product behaviour to satisfy a guard, when the guard's allowlist entry was merely stale.

**What to do:** give the cold fixer the commits of earlier cards, and tell it to prefer updating a moved allowlist entry over changing behaviour, or to report the choice instead of making it.

Provenance: task `fabric-core-add-clone`, notes `11-clone-flow.md`.
