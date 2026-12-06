# Narrow each task session in an area to the folders its role needs

Inside a closed area every process shared the hub's one Landlock domain, so any agent could read every worktree of the hub.
A session of a task worktree now nests a second domain below the area's before its provider starts.
That domain grants only the session's own pair, the Bolt checkout, their git directories, the area's temp directory,
a connect grant on the hub's farm directory, and the directory of the running lym binary when it lies in the hub.
The session keeps every grant the area holds outside the hub.
It can neither read nor write a sibling task's worktree, and it is given no access to the hub's tmux socket, so it starts no pane.
A hub without an area runs as before.

## What changes

- `lym area session --command <line>` is a new hidden verb.
  A pane runs it ahead of a session's provider line.
  It narrows the process with `areaengine.Narrow`, then runs the line in `/bin/sh` as its own child and returns the child's exit code,
  so the pane's foreground process is never a bare shell.
  Outside an area it runs the line as it is.
- `shuttleengine` wraps both provider lines of a launch (start and resume) through that verb when the process runs inside an area.
  When it cannot tell whether it does, it wraps anyway, so the verb fails the same way and no session starts wider than its role allows.
- `areaengine` gains a `rules` supervisor verb that returns the area's ruleset,
  `SessionRuleset` (the pure rule derivation), `NarrowsToPair` (which strands narrow) and `Narrow` (nest a domain without installing a second seccomp filter).
  `callFromInside` is factored out of `askFromInside` so both share one dial-and-call path.
- A narrowed session's processes carry `LYM_AREA_NARROWED=1`.
  `hubgeom.RefuseSpawnOutsideArea` refuses on it, because a hub-wide daemon (creel, dobby) started from there would inherit the narrowed domain
  and could not reach the hub's tmux socket.
- `docs/overview.md`, `PATTERN.md` and the package docs describe the new verb and the narrowing.
  `docs/research/platform/area-access-probes-2026-12.md` is updated to match.

## Design decisions

- **Which sessions narrow.**
  The session's strand name decides.
  A name carrying a task slug narrows, unless its role is one that starts strands through the hub's tmux server or acts across worktrees:
  the orchestrator, driver, tackler, piecer, webster's Merriam and recovery sessions, the weaver's batch session and the two gate fixers.
  Those keep the area's whole domain.
  A session of the prime has no slug, so it keeps the whole domain too.
  A strand name that does not parse refuses, so no session starts on a guess.
- **Nesting, not replacing.**
  The session's ruleset is the area's rules minus the hub-root and area-root grants, plus the grants above.
  Landlock only intersects, so no later domain widens it.
  `SessionRuleset` refuses, with the restart way forward, when the area's rules lack the hub-root or the area-root rule.
- **The area root is replaced by the temp directory.**
  The area root holds the hub's tmux socket directory, so granting it would give a narrowed session write on that socket.
- Narrowing needs `no_new_privs` and nothing else, as the probe record shows.

## To check by hand

- The temp directory the area sets is shared by every session of the area.
  A narrowed session keeps write on it, so it can read and write the other sessions' temp files (`areaengine/session.go`, `SessionPlaces.TempDir`).
- Every session of the prime keeps the whole hub domain (`internal/areacli/session.go`, `hubWideRoles`).
  A prime session has no task pair to narrow to, so it keeps the hub's whole domain.
- A strand stored before its hub's area was on, or launched by a binary without the session verb, resumes with the area's whole domain until launched afresh.
- The Bolt checkout is granted whole with write (`areaengine/session.go`, `SessionPlaces.Bolt`).
  A narrowed session can rewrite the hub's config, specs, stencils and board that hub-wide sessions read.
  Narrowing it to the parts a role reads is not done.
- No test ran a real provider through the verb in a live area on this change's own account.
  Start a task session in an area and confirm that it reads its own pair and the Bolt checkout, and that a sibling worktree fails to list.

## Merge danger

**Door:** two-way
**Blast radius:** area
