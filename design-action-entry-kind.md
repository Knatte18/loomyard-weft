# The board entry kind action, its operator-only script config and its release rules

`action-entry-kind` · Task · feature, board, config, heddle, docs

Decision record: [Sketch](decision-action-entry-kind.md)

Depends on: [`peer-join-and-roles`](design-peer-join-and-roles.md)

Filed from the Sketch `script-entries`.

Takes: Today's kinds task, note and project in internal/boardengine, and the hub-wide config modules of internal/configreg. The config module action lives in a leaf package of its own, internal/actionconfig (new), so that internal/boardengine can read the script names without importing the runner. internal/boardengine/store.go, internal/boardengine/render.go and internal/boardcli/cli.go may not grow, so new code goes into files of its own.
Delivers: D1: whole, but for the field holds, which action-landing-holds adds together with everything that reads it. The guards on the status running are built here over the stored status, although action-runner is the first to write it. D2: the module, its guard on --set, --unset and the editor, and the row set-action-script, with the keys command, timeout_min and operator_release. The key replaces_lym comes with action-stop-and-report and the key holds_landings with action-landing-holds, each with the code that reads it. D6: the release guard, the operator's stamp with its script name, its renewal at every release, and the return to draft after another session's change of script or depends_on. The dobby's check of the stamp at a start comes with action-runner, and the same rule for a change of holds with action-landing-holds. D12: whole. Of D9, which action-landing-holds completes: the section Actions in the README, the hub view and the static board page, outside every project, with handle, title, script, what the action waits for, what waits for it and status; the layer Action in lym board list, weighed as a task in another entry's layer; release and removal in the hub view; the refusal of removal, of rename and of a change of script or depends_on while the action is running, and of a change of those two fields once it is done, with slugs the board strips or rewrites by itself let through. Of D3, the rules on a write of depends_on: a write that adds an entry under an open beam is refused with the outermost open beam named, the board's own rewrites excepted, and the cycle check counts every action that is not done as waiting for every front task of the prime that is not done or abandoned, for that check alone. Until action-runner lands, a released action waits and nothing starts it.
Exports: The config loader of internal/actionconfig, called by the script check and the release guard in internal/boardengine and registered in internal/configreg. The entry field script and the operator's stamp, read by the release guard, the listing and the hub view in this part. The board's reading of what waits on an action, called by the README, the hub view and the static page in this part.

The part changes these packages:

- internal/boardengine (about 1130 changed lines)
- internal/actionconfig (about 210 changed lines)
- internal/configcli (about 130 changed lines)
- internal/hubview (about 120 changed lines)
- internal/boardcli (about 90 changed lines)
- internal/stopclass (about 50 changed lines)
- internal/configreg (about 10 changed lines)
- cmd/lym (about 10 changed lines)
- internal/heddleengine (about 10 changed lines)
- contracts/specs (about 20 changed lines)
- docs (about 60 changed lines)
