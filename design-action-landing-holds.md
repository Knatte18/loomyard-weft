# An action holds named tasks before they land, and the docs of actions as a whole

`action-landing-holds` · Task · feature, landing, board, batten, loom, config, testkit, pattern, docs · starting · Worktree-Create

Decision record: [Sketch](decision-action-landing-holds.md)

Depends on: [`action-stop-and-report`](design-action-stop-and-report.md)

Filed from the Sketch `script-entries`.

Takes: The kind and its rules from action-entry-kind, the start and the settling from action-runner, and lym action stop and replaces_lym from action-stop-and-report, which the docs describe. internal/landingshed reads no board itself and may not import internal/boardengine: the holds reach it as one more seam in its Deps, wired in internal/loomcli/landingdeps.go. A run that waits in Finalize counts as holding a run place today, so the held run is taken out of the count in internal/battencli/dobbyreads.go. A long wait can open a row-overrun stall today, so the hold joins DeclaredWait in internal/battencli/dobbynotice.go. internal/landingshed/finalize.go may only shrink.
Delivers: D7: whole, with the entry field holds and the refusal of that field on every other kind that D1 names. D2: the key holds_landings. D3: the edge from a held task to the action that holds it in the board's cycle check, and with it the refusal of a front task that waits on an action through a held task. D6: the return to draft after another session's change of holds. D9: what earlier parts left, which is held tasks marked as held on the row, and the refusal of a change of holds on a running and on a done action. D11: the docs on when to use landing.deploy and when an action. The failed line of D8 names the held tasks too, through the board's reading of what waits on an action. The docs of the whole feature in docs/overview.md, with lym's own deploy as the worked example.
Exports: The board's reading of the actions that hold a task, called by the Finalize seam in internal/loomcli and by the place count and the declared wait in internal/battencli. The field holds, read by that reading, the README and the hub view. The key holds_landings, read by the board's check of a write to holds.

The part changes these packages:

- internal/boardengine (about 480 changed lines)
- internal/landingshed (about 450 changed lines)
- internal/loomcli (about 130 changed lines)
- internal/battencli (about 110 changed lines)
- internal/actionconfig (about 30 changed lines)
- internal/boardcli (about 20 changed lines)
- internal/hubview (about 20 changed lines)
- internal/parentlock (about 10 changed lines)
- internal/testkit/mergekit (about 10 changed lines)
- internal/testkit/envkit (about 10 changed lines)
- docs (about 150 changed lines)
- pattern (about 20 changed lines)
