# Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of

`plan-ahead-check` · Task · feature, loom, shed, stencil, fabric, board, report · draft

Decision record: [Sketch](decision-plan-ahead-check.md)

Depends on: [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md), [`board-readme-views`](design-board-readme-views.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: The Sketch's D2 and D9 as the record states them. Of D2 it builds: the Ahead-Check row between Record-Seed and Drift-Baseline in contracts/recipes/jacquard-recipe.yaml, registered in the one shedrecipe map; its entry step that removes a record holding a verdict and clears ahead_of, and keeps a record holding only the first-yield time; no record when every dependency has landed; the snapshot of each unlanded dependency's decision record and plan into _lym/loom/ahead/<slug>/ through fabric from the dependency's records branch, local tip when its pair stands here, otherwise origin's; the Stuck on an unreadable tip with the way forward lym fabric pull then lym loom resume; the yield on a snapshot plan lacking approved: true while the dependency counts as planned, recording the first yield's time; the wait verdict past tapestry.plan_ahead.snapshot_wait_min with the reason snapshot plan not approved; the wait verdict with no session for a dependency that no longer counts as planned; the check session from contracts/stencils/loom/loom-template-ahead-check.md (new) at tapestry.plan_ahead.check_model; writing B's ahead_of with the verdict. It leaves to ahead-await-merge D2's goto refusal after a code commit, the park at Ahead-Await and the re-call past Run-Shed's respawnCap that the round-3 added entry requires. Of D9 it builds every bullet. The record's second Open risks bullet is superseded by the three Added after Discussion entries, which delete it and change no decision: the part carries it only because the record still holds it, and builds nothing on it.
Delivers: The Ahead-Check row and its tier0 and tier1 tests; the plan-ahead record at _lym/loom/plan-ahead.json with its one parser in internal/loomshed over state.ReadJSON and state.UpdateJSON, keeping unknown keys, whose shape holds every field D2's record bullet names: the dependencies, each snapshot's source tip, the verdict and its reasons, the first snapshot yield's time, and the park mark, merged tip, realigned mark, merged mark and settled mark that later parts write; the settings tapestry.plan_ahead.check_model and tapestry.plan_ahead.snapshot_wait_min through the row's setting lookup, check_model defaulting to tapestry.plan.reviewer_model or its first entry, snapshot_wait_min to 60 and refusing a value below 1, each message naming the key through configengine's key-name helper; the board task field ahead_of with its own setter, committed and pushed like a status transition and never through SetRunStatus, joined to replayFields, carried by every other writer, cleared on cancel, discard and landing, and rendered in the At cell and design-doc meta line as parked ahead of <slug> when the status names one of the DependencyAwait rows Ahead-Await and Dependency-Await, and plans ahead of <slug> otherwise.
Exports: The plan-ahead record type, its path and its parser in internal/loomshed; the snapshot directory layout _lym/loom/ahead/<slug>/; the row name Ahead-Check; the two settings; the boardengine Task field ahead_of and its setter; the row names Ahead-Await and Dependency-Await as the board's render reads them, which ahead-await-merge registers on the DependencyAwait engine.

The part changes these packages:

- internal/loomshed (about 650 changed lines)
- internal/shedrecipe (about 40 changed lines)
- contracts/recipes (about 10 changed lines)
- contracts/stencils (about 70 changed lines)
- internal/loomengine (about 80 changed lines)
- internal/fabricengine (about 100 changed lines)
- internal/boardengine (about 350 changed lines)
- internal/loomcli (about 80 changed lines)
- internal/reportengine (about 5 changed lines)
