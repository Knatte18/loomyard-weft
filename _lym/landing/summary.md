# Narrow each session inside a closed area to the folders its role needs

Until now a closed area was one Landlock domain per hub, so every agent session of the hub could read and write every worktree of that hub.
This change nests a narrower domain below the area's for each session of a task worktree.
Such a session then reaches, inside the hub, only its own pair, the Bolt checkout and the git directories of their repositories.
A hub without an area runs as before: nothing changes outside an area.

## What changes

- **`internal/areaengine`** gains the pure core of a session's domain (`session.go`).
  - `NarrowsToPair` decides from the strand name whether a session narrows.
    A session whose name carries a slug narrows.
    Sessions of the prime keep the area's whole domain.
    So do the orch, a run's driver, tackler and piecer, and their numbered forms.
  - `SessionRuleset` builds the narrowed ruleset from the area's ruleset.
    It keeps every rule but the hub-wide write grant on the hub root, so every grant outside the hub stays as it was, socket grants included.
    In place of the hub root it grants every right but socket connect on the session's worktree, its records sibling, the Bolt checkout and their git common directories.
    It adds a connect grant on the hub's farm directory, and read and execute on the lym binary's directory when that lies in the hub.
    It refuses an area ruleset with no rule on the hub root, since the session could then not narrow at all.
  - `Narrow` nests that ruleset below the current domain.
    Like `Restrict` it first closes the inherited descriptors and sets `no_new_privs`, and it installs no second seccomp filter.
  - The supervisor serves a new `rules` verb that answers the area's ruleset to a process inside, and `HubRulesFromInside` is its client.
  - `SessionLaunchLine` composes the pane line `lym area session --command '<provider line>'`.
- **`internal/areacli`** gains the hidden verb `lym area session`.
  Inside an area it reads `LYM_STRAND_NAME`.
  For a narrowing session it gathers the pair, the Bolt checkout and their git directories, asks the supervisor for the area's ruleset, and narrows.
  Only then does it run the provider line under `/bin/sh` as its child and answer the child's exit code.
  Outside an area it runs the line unchanged.
- **`internal/shuttleengine`** wraps the provider lines of every launch, relaunch, account relaunch and opened session with that verb.
  It does this only when the spawning process runs inside an area, so both engines take the same path.

## Design decisions

- **The decision rests on the strand name, not on the engine or the config role.**
  The launch line exports the name before the provider line runs, and the name carries both the slug and the role.
  A name that does not parse refuses the start rather than guess.
- **A narrowed session gets no grant on the hub's tmux socket.**
  Any client of that socket can have the server run a command in the area's domain, for example with `new-window`, which would undo the narrowing.
  So the roles that start panes keep the area's domain: the driver and tackler drive a run, the piecer repairs one, and the orch works across worktrees.
- **The Bolt checkout and the git common directories are granted whole.**
  The Bolt checkout holds the hub's config, specs, board, logs, run-process records, gate slots and the area's engine config directories and Go caches, all of which a session's own lym verbs write.
  The common directory holds every worktree's git admin directory and every branch's objects, but no other worktree's files.
- **The farm directory gets a connect grant.**
  A socket made in another domain needs one under ABI 9, and the farm listener may have been started by another session.
  The directory is granted only when it exists when the session starts.
- **The area's ruleset comes from the supervisor, not from a file in the hub.**
  The supervisor builds it on the host from the area file and lym's geometry.
  A file inside the hub could be rewritten by any session to widen the next one.
- **The verb waits on its child instead of exec'ing into the shell.**
  Reed reads a pane whose foreground process carries the start shell's name as a dead strand.
  With `/bin/sh` as both the pane's shell and the exec'd shell, a live session would read as dead.
- **A step that fails starts no session**, so no session runs wider than its role allows.
  Outside an area the verb runs the line unchanged, so a session recorded inside an area still resumes once the area is turned off.
- **The hub keeps its one domain.**
  Each session nests at most one level below it, well within Landlock's limit of 16 nested domains.

## What is not measured

No session ran inside a live area during this change.
The narrowing itself is tested in a child process on this kernel: after `Restrict` to a hub and `Narrow` to one worktree, a read in the sibling worktree gets `EACCES` and a read in its own worktree succeeds.
Two things rest on reading rather than measurement:
that a nested domain needs a grant to connect to a socket made in the area's domain, which the ABI 9 study left unmeasured,
and that every lym verb a task session runs stays within the granted folders.
Two consequences are known and left for later.
`lym loom peers` from a narrowed session reads no other pair and reports each one as unreadable.
A hub daemon that a narrowed session starts, such as the creel daemon when none runs, would inherit the narrow domain.

## Tests

- `TestSessionDomain` (tier 0) covers which strand names narrow, the exact narrowed ruleset, the rules left out, the refusal of an area ruleset with no hub-root rule, and the pane line.
- `TestNarrowKeepsOnlyTheSessionsFolders` (tier 1, Linux) restricts a child to a hub, narrows it to one worktree, and reads in both worktrees.
- `TestRunSessionOutsideAnAreaRunsTheLineAsItIs` (tier 1) covers the pass-through and its exit code.

## Merge danger

**Door:** one-way
**Blast radius:** area

Strands launched inside an area store the wrapped provider line in reed's state.
After a revert, an older binary that resumes such a strand finds no `lym area session` verb, and that session does not resume until it is launched afresh.
Only hubs whose area is on are affected, and the area is off by default.
