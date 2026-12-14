# Lens review

Every lens returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicates across lenses are merged on one line, naming each lens.

- coverage 1, BLOCKING; row-validity 3, MEDIUM — card 10 read a run owned elsewhere from its local pair (`internal/pairteardown/runread.go:283-287`): fixed as proposed: `readRuns` reads such a run's child through `fabricengine.OriginRunStatus` before `runfsm.Judge` and skips the local-only reads; the `TestListHubs` row now drives the local copy away from the pushed one and wants the pushed halt.
- coverage 2, MEDIUM; row-validity 1, MEDIUM — card 7's "refused before any child runs" checks passed even if a child ran: fixed as proposed: the tier1 test wants `checkAction`'s own exact 422 texts and no kept outcome.
- coverage 3, MEDIUM — card 10's owner refusal had no reaching test: fixed as proposed: `TestListHubs` posts `cancel` for the run owned by oslo and wants the owner's 422.
- coverage 4, MEDIUM; guard-reach 1, MEDIUM; way-forward 4, MEDIUM — a stop bypassed D1's hold and open's mode switch raced it: fixed as proposed: card 7's `lifecycle.check` takes `stopped` and `watchServer` exits on a stop only once no action is in flight; card 11's `awaitActionsAndEnd` signals first and then waits for the lock; `TestLifecycle` gains the stop row.
- coverage 5, LOW — run verbs ran in the prime against D9: fixed as proposed: `decision` and `answer` run in the run's task worktree with no slug; `cancel` stays in the prime, forced by `internal/battencli/cancelcmd.go:57`, which the card now says.
- coverage 6, LOW; row-validity 8, LOW — card 9's `FarmPanel` row reached no unpaired note and asserted no text: fixed as proposed: a subtest over a `ReadFarm` with no machine wants the unpaired line; the card states that a nil `ReadFarm` reads the same.
- coverage 7, LOW — `agentname.LymBinEnv` missing from the dropped session variables: fixed as proposed: added to `sessionEnvNames`.
- row-validity 2, MEDIUM — a module file that does not load would not make the child refuse (`internal/configcli/configcli.go:429-431`): fixed as proposed: the overview and cards 8 and 9 write bytes that do not parse as YAML, so the write refuses at the parse.
- row-validity 4, LOW — `TestDevMode`'s drop of a dev path repeated `TestRun`: fixed as proposed: that step is cut; only the marking stays.
- row-validity 5, LOW — `TestDevMode` should be part of `TestServer`: fixed as proposed: it is now `TestServer`'s `DevMode` subtest.
- row-validity 6, LOW — nil `Options.Replaced` had no meaning: fixed as proposed: nil reads as not replaced; a nil `Flights` reports no flight.
- row-validity 7, LOW — card 2's assertion placement: fixed as proposed: the assertion follows the broken record's write.
- forced-edits 1, MEDIUM — card 11 re-signed `writePage`, `loadLayouts` and `serveStatic` without arrows or callers: fixed as proposed: re-sign arrows added and every caller listed.
- forced-edits 2, MEDIUM; forced-edits 4, LOW — panel and header templates bypassed the dev source: fixed as proposed: `PanelRequest` carries the dev source and `PanelRequest.template`; every panel's `Render` and `serveHeader` are listed; the subtest also changes `inbox.html`.
- forced-edits 3, MEDIUM — nothing wrote `State.Actions`: fixed as proposed: `lifecycle` gains a `changed` hook and `noted()`, `Run` wires it to `stateRecord.setActions`, `serveAutonomy` calls `noted()` once its pid is known.
- forced-edits 5, LOW — the docs' URL table and state row went stale: fixed as proposed: cards 7, 8 and 11 add their routes and state fields.
- forced-edits 6, LOW — `PATTERN-config-layers` background lacked the new reader: fixed as proposed: card 4 extends it.
- forced-edits 7, LOW — hubgeom's doc says it spawns nothing: fixed as proposed: card 3 edits `doc.go` to name `SetAutonomy`'s child.
- forced-edits 8, LOW — `hubview` reaches `lymcwd` through `runproc`: fixed as proposed: the overview says "directly" and names the indirect import.
- guard-reach 2, LOW — `serveEnd` with no running child had no stated answer: fixed as proposed: 422 naming the next refresh, signalling nothing.
- guard-reach 3, LOW — the owner refusal was shadowed by the worktree check: fixed as proposed: card 10 runs it first.
- way-forward 1, MEDIUM — the tenting switch had no end action: fixed as proposed: card 8 shows its running child with the end action.
- way-forward 2, MEDIUM — the closing 409 named no way forward that could succeed: fixed as proposed: it names each action in flight from `notes()` and how to end it.
- way-forward 3, MEDIUM — the anchor note's end action fails once no server holds the child: fixed as proposed: card 6's note also names ending the pid's process group.
- way-forward 5, MEDIUM — open's wait was uncapped and could hold on a stale list: fixed as proposed: it waits on the server lock and a named session's keep-warm cap, refusing at the cap with the actions and their way forward.
- way-forward 6, MEDIUM — a plain serve inherited the dev directory (`internal/hubview/run.go:192`): fixed as proposed: `startingState` takes `DevDir` from `Options.DevDir` unless it re-execs; `TestRun`'s first subtest wants it empty.
- way-forward 7, LOW — dev mode's 403 named no way forward: fixed as proposed: it names `lym view open` without `--dev`.
- way-forward 8, LOW — `checkAction`'s 422s named no way forward: fixed as proposed: each refusal's text names one.
- way-forward 9, LOW — the owner refusal omitted the handover: fixed as proposed: it names `lym adopt <subject>` from the run's `AdoptSubject`.
- way-forward 10, LOW — the farm panel's unpaired and unreadable-throttle states named no next step: fixed as proposed: the unpaired line names `lym gate farm pair`, and an unreadable row keeps its switch, whose `throttle-off` rewrites the record.
