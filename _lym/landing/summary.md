# Read a session of another PID namespace as unproven, not dead

A confined session registers the PID it has inside its own PID namespace.
A reader outside looked that PID up in its own namespace, found no process, and read the live session as `dead`
with cause `process-gone`.
Its messages were then held, `lym tender revive` skipped it, and `lym loom resume` answered that the run was already
running, so the run had no way to take an answer.

Claude's session prober now reads the registry entry's `pidDomain`.
An entry that names another PID namespace proves neither life nor death,
so the session reads the state its turns give instead of `dead`.
`internal/proc` gains `PIDNamespace`, which reports false on Windows.

Closes #465

## Design decisions

- **Unproven rather than alive.**
  A PID from another namespace names no process, or an unrelated one, to the reader.
  The cost is that a confined session whose process has died is no longer read `dead` from outside on the strength
  of this entry; it keeps the state its turns give.
- **A missing namespace keeps the old behaviour.**
  An entry with no `pidDomain`, or a reader that cannot name its own namespace, has the PID looked up as before.
- **The resume and holder checks are unchanged.**
  `CheckResume` and `SessionHolder` still look the PID up in the reader's namespace,
  so from outside the confinement a live confined session can read as held by no process.
  The `claudeengine` package doc states this bound.

## To check by hand

- Run a tented session, let it wait for an answer, and confirm that `lym tender status` does not read it `dead`
  and that a `lym creel` message reaches it.
  The added test covers `processLiveness` with written registry entries, not a live confined session.

## Merge danger

**Door:** two-way
**Blast radius:** `claudeengine`
