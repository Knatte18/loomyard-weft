# Start every agent session outside tenter

No agent session starts, resumes or revives inside `lym tenter run` any more.
Every session now runs the way it did with `shuttle.tenting` off, which was the default.

## What goes

- The wrap around a launch, the check start before it, the probes of what the policy lets a session reach,
  and the resume of a running session when the switch changed.
- The confined Claude config directory with its stand-in login, its links to the shared account files and the login renewal.
- The `shuttle.tenting` switch in config, in reed's status bar and in the hub view, and the hidden `lym shuttle tenting-set`.
- The dobby's watch of the tenter policy, its relay of tenter's budget events and its restart of creel's daemon.
  It still tells the orch of a login that runs out within two days.
- The shipped agent policy, the hub's agent cache and the language table's `tent` block.
- The passages on tented sessions in the docs, the PATTERN entries, the specs and the stencils.
  Records under `docs/research` and `docs/benchmarks` are unchanged.

The removed code stays readable at the tag `before-tenting-removal`.

## Design decisions

- **`shuttle.tenting` is a retired key.**
  A config file of any layer that still sets it, to any value, loads, and sessions start.
- **State an older build wrote still works.**
  A stored pane line wrapped in `lym tenter run` is revived without the wrap,
  and a transcript under the old `claude-tent` directories is still found on resume.
  A session already running in a tent runs on in it until it ends.
- **creel judges every receiving strand untented.**
  It no longer reads a launch record, so a sender counts as tented by its process's network namespace.
  A sender whose namespace or pane cannot be told still counts as tented.
  A refused tented sender is told to post to its hub's orch.
- **A pane whose memory scope cannot start runs uncapped, with a warning.**
  Only a tented launch refused to start there.
- **What protects without a tent stays:**
  git's overridden hooks and repository-named programs, the refusal of executable and sourced-file keys in a worktree's config,
  `GOTOOLCHAIN=local` with `-mod=readonly`, and VS Code windows opened with no trust.
- **`lym tenter` and the checks for being inside a tent stay**, since they do not depend on how a session starts.
  `internal/tenting` keeps only what they and the revival of old pane lines use.
- **The operator-approval refusal has no producer left.**
  Only a start tenter refused returned `shedengine.RefusalOperatorApproval`.
  The type and its handling in the driver, the run relay and the dobby stay, since they are general.
- **Two example texts name another step.**
  The autonomy table and the board's `user` label gave a tenter approval as the step only the operator can take.
  They now give the approval of a peer machine.

## To check by hand

No live agent session was started with this build.
Start one Claude and one Codex session in a hub whose `shuttle.yaml` still holds `tenting: true`,
and check that both start and that neither pane's process tree holds a `lym tenter` process.
On a reed server that ran before the upgrade, check that the status bar redraws without the tenting switch.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
