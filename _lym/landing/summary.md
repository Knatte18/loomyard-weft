# At full autonomy, lym releases notes as tasks and holds held rounds

At `beam.autonomy: full` the orch no longer spends turns turning notes into released tasks, removing done notes, or
flipping the level to get past a round nobody may accept.
Cold agents and the autonomy module now do these.
Below `full` these steps stay where they were.

- **Bundling.** While no triage agent is in flight, the dobby starts one on a sweep line over the notes triage did not
  take. It makes draft `darn` tasks, or a draft `motif` task for a note that needs a Discussion.
- **Release.** The autonomy module releases each unparked draft task under its worktree, whoever made it, and mails
  the orch one `released <slug>:` line.
- **Tidy.** The board-tidy agent removes a note whose whole work a landed commit already did.
- **Held rounds.** The module holds a run over a review round that no accept or continue passes, and posts one
  `[operator] held <slug>:` line to Slack. It also holds a run whose halt reads `settle: operator`, posting nothing more.

At every autonomy level, the upkeep checks now file a dead-code note as `enhancement`, not `bug`.

The orch role texts, board policy, glossary, README and `docs/overview.md` follow.

## Design decisions

- The settlement table decides each step. `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft`
  move from `orch` to `lym` at `full`, and `tidy-remove-note` and `held-round-hold` are new rows.
- The module never promotes a note. Only the triage agent or, on a handed-on line, the orch makes drafts.
- A release adds to `depends_on` each running or released task sharing a module label, and each such task released
  ahead of it. It leaves out one that already waits on the task, directly or through other entries.
- A task in a project that is neither done nor a beam is released only with its project, once every draft member
  qualifies. The release reads the board again before writing, and a refused write drops that release for the tick.
- A hold or held line that fails stays owed in the relay record and is retried each tick.
  A hold refused because another machine owns the run is not retried.
- The board's triage guard now accepts recipe `motif` as well as `darn`.
  The triage agent's prompt offers `motif` only where the `motif-from-note` row gives lym that step.
- `tendercli.HoldRun` is the in-process form of `lym tender pause --hold`.

## To check

- `internal/autonomyengine/release.go` (`planReleases`): the project named for bundled fixes gets no exception.
  A task there used to be released on its own, and now waits until every draft member of that project qualifies.
  The board config has no key naming that project.
- `internal/autonomyengine/held.go` (`retryHeld`): an owed `settle: operator` hold is retried without reading the halt
  again, so it can hold a run the operator has since settled and resumed.
- `internal/autonomyengine/module.go` (`Hand`): with no orch strand recorded, a notice returns before the hold is
  tried.
- The comments on `beam.triage_wait_h` in `internal/dobbyengine/template.yaml` and `config.go` are stale: they still
  say the orch reads the value, and omit that it also spaces repeat sweeps.

## Merge danger

**Door:** one-way
**Blast radius:** board
