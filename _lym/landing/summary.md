# Stop reading a live confined session as dead

A live Claude session running confined could read as `dead`, cause `process-gone`, while its process ran.
Messages to it were then held, and a revive skipped it, so a session waiting for an answer could not receive one.

## Cause

Claude Code registers each session in a file that holds the process's pid.
A confined session runs in its own PID namespace, so it registers a small namespace-local pid such as 23.
The liveness check looked that number up in the reader's namespace, found no process and took that as proof of death.

## Change

- The registry entry's `pidDomain` field, which names the PID namespace the pid counts in, is now read.
- An entry from another PID namespace than the reader's proves neither life nor death, so the process reads unproven.
  The session then keeps the state its turns give: one that waits at a turn end reads idle or asking, and takes messages.
- `proc.PIDNamespace` returns the calling process's namespace.
  It reports false on Windows, where the check is unchanged.

An entry of the reader's own namespace, and an entry with no `pidDomain`, read as before.

## Design decisions

- The check does not translate the foreign pid to a pid of the reader's namespace.
  Unproven is the reading the liveness contract gives every doubt, and it is enough for the session to take messages.
- A confined session whose process dies without a session-end event no longer reads dead from this check when read from outside.
  The earlier reading gave the same answer for live and dead sessions, so it carried no information.
- The check that refuses to resume a session a live process holds reads the same pids and is unchanged.
  From outside it still finds no holder for a confined session.
  An unproven holder there would block every resume after a leftover entry, so that check needs a different rule.

## Tests

`TestProcessLiveness_PIDNamespace` covers a gone and a live pid, each in another namespace and in the reader's own.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
