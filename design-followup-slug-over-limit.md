# Prescribed research follow-up slug exceeds the board's 32-character limit

`followup-slug-over-limit` · Task · bug, darn, stencil, board

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md), [`all-hubs-view`](design-all-hubs-view.md), [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md), [`gate-runs-view`](design-gate-runs-view.md), [`dependency-await-board-lock`](design-dependency-await-board-lock.md)

Imported from [issue #456](https://github.com/Knatte18/loomyard/issues/456).

**What happened.** "The research follow-up note's prescribed slug, the task slug with `-decisions`, is 35 characters and the board refuses slugs over 32", so the agent filed the note under a slug of its own choosing.

**Why it is abnormal.** lym's instructions prescribe a slug that lym's board refuses whenever the task slug is long, and whatever looks the note up by the prescribed slug will not find it.

**What to do.** Make the prescribed follow-up slug fit the limit (shorten the suffix or define a truncation), or cap task slugs so the suffixed form always fits.

Provenance: farm-tier2-after-throttle/Darn-Write.md
