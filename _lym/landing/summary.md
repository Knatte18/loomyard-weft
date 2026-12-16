# Find the live holder of a session registered in another PID namespace

A confined Claude session registers the PID it has inside its own PID namespace.
`CheckResume` and `SessionHolder` looked that PID up in the reader's namespace.
From outside the confinement they found no process, or an unrelated one whose start time differs.
A resume was then let through while the session still lived, so two processes could drive one session.

Both now read the registry entry's `pidDomain`.
When it names another PID namespace, they look for the process that has the entry's PID there.
They then apply the existing start-time rule to that process.
`internal/proc` gains `PIDInNamespace` for the lookup: it matches `/proc/<pid>/ns/pid` and the last `NSpid` value.
It reports false on Windows.

## Design decisions

- **The holder is named by the reader's own PID.**
  `SessionHolder` and `SessionHeldError` return the translated PID, since callers register or end the process by it.
- **A leftover entry blocks nothing.**
  An entry whose namespace is gone, or holds no process with that PID, reads as held by no process.
  So does one whose process has another start time than `procStart`.
- **An entry without a readable namespace keeps the old lookup.**
  An entry with no `pidDomain`, or one that names no PID namespace, has its PID looked up as before.
- **The choice of project directory follows the same rule.**
  The lookup that finds a running session's config directory shares the holder check,
  so it now also sees a live confined session from outside.
- **The session prober is unchanged.**
  It still reads an entry of another PID namespace as unproven.
- **Bound: a reader inside a confinement.**
  It sees only its own PID namespace and those below it,
  so a live session registered elsewhere still reads there as held by no process.
  The `claudeengine` package doc states this.

## Tests

`TestClaude_HolderInAnotherPIDNamespace` starts a process in a real PID namespace and writes registry entries for it.
It covers the live holder, a PID the namespace lacks, a gone namespace and a different start time.
It skips on a host that refuses unprivileged user namespaces.

## Merge danger

**Door:** two-way
**Blast radius:** `claudeengine`
