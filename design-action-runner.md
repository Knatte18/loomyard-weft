# The dobby starts an action, a detached runner runs its script under the landing locks, and the dobby settles it

`action-runner` · Task · feature, dobby, batten, board, process, pattern, docs

Decision record: [Sketch](decision-action-runner.md)

Depends on: [`action-entry-kind`](design-action-entry-kind.md)

Filed from the Sketch `script-entries`.

Takes: The kind, the config module, the release stamp and the depends_on rules of action-entry-kind. The waits and effects of the Land row are unexported today, in internal/battenshed/land.go and internal/battencli/land.go: this part exports them over a small seam and leaves the Land row calling them. Today's Land pulls under the prime run lock, which D4 calls the prime lock; the runner takes it beside the parent lock. internal/beamcli/dobbydeps.go, internal/battencli/wire.go and internal/dobbyengine/loop.go are at or near their length limit, so the new step and its wiring go into files of their own. An end of every process of the hub's owner in internal/runproc must spare or knowingly end the runner. Where the script process starts, use verifyrun.RunTied.
Delivers: D3: the start by the prime's dobby with every condition, the order of release, the status running with run id and machine, and the failure of an action whose script left the config. Its rules on a write of depends_on are in action-entry-kind, and its edge from a held task in action-landing-holds. D4: every step, limit and failure but the reads of the stop mark, which come with action-stop-and-report. D5: the run record, its tolerant reading, the end of a dead runner's stray script, and the settling of success, failure, not started, a dead or unclaimed runner and a run of another machine. The rows on a stop mark and on replaces_lym come with action-stop-and-report. Of D6: the start of an operator_release script only on a stamp that names the entry's script, and the return to draft otherwise. Of D9, which action-landing-holds completes: the commit and the settled time on the row, and the prune that keeps a done action for 7 days after it settled.
Exports: The runner of internal/actionengine, called by the hidden verb of internal/actioncli. The start of a runner and the reading of a run record, called by the dobby's new step through internal/beamcli. The start write and the settling write of internal/boardengine, called by the same step. The shared clean wait, pull and push wait of internal/battenshed and internal/battencli, called by the Land row and the runner. The runner's role in internal/runproc, registered by the runner.

The part changes these packages:

- internal/actionengine (about 880 changed lines)
- internal/actioncli (about 220 changed lines)
- internal/dobbyengine (about 300 changed lines)
- internal/boardengine (about 190 changed lines)
- internal/battenshed (about 100 changed lines)
- internal/beamcli (about 90 changed lines)
- internal/battencli (about 60 changed lines)
- internal/hubview (about 10 changed lines)
- internal/runproc (about 10 changed lines)
- cmd/lym (about 20 changed lines)
- docs (about 30 changed lines)
- pattern (about 50 changed lines)
