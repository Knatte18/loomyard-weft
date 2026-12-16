# Refuse resuming a session still held in another PID namespace

A tented Claude session registers its pid as counted inside its own PID namespace.
`SessionHolder` and `CheckResume` in `claudeengine` looked that number up in the host's namespace,
so they found no holder and did not refuse a resume while the session lived.

Both now find the process with that pid in the namespace the entry's `pidDomain` names,
and report it by the caller's own pid, in `SessionHeldError.PID` and in `SessionHolder`'s result.
The same rule decides which config directory's registry holds a session's live entry.
Every caller of `SessionHolder` now sees a confined session's holder too:
stopping a step, the re-prompt's relaunch, and the orchestrator start, which records the holder's pid.
The lookup is the new `proc.PIDInNamespace`, which matches `/proc/<pid>/ns/pid` and the last `NSpid` value;
it reports no process on Windows.

## Design decisions

- **A leftover entry does not block a resume by itself.**
  An entry of another namespace whose process is not found holds nothing.
  A later namespace can reuse the number, and an entry that records a `procStart` is then rejected by start time.
- **A failed lookup is not read as "no holder".**
  It happens when `/proc` cannot be listed,
  or when no match is found and the status of a process in that namespace cannot be read.
  `SessionHolder` then returns an error, and `CheckResume` returns a warning and proceeds,
  as it does for an unreadable registry.
  The choice of config directory treats that entry as holding nothing.
- **A process whose namespace link cannot be read is skipped without an error,**
  since other users' processes always refuse the read.

## Limits

- A reader sees only its own PID namespace and those below it.
  From inside a confinement, a live session registered elsewhere can still read as held by no process.
- The session prober is unchanged: an entry of another namespace still proves neither alive nor dead.

## To check by hand

- No resume against a live tented Claude session was run.
  Start one, try to resume its session from the host,
  and confirm that the refusal names the session's host pid.
- The new test in `resume_linux_test.go` uses a `sleep` process in a real PID namespace with a hand-written
  registry entry, and skips on a host that refuses unprivileged PID namespaces.
  Confirm that it runs rather than skips where you verify this.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
