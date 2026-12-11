# Stop PR-Review, beam PR verbs and pair teardown's close inside a tent

Inside a tent, four GitHub writers already refused: `lym board intake close`, `lym board intake import`'s close, Finalize and `lym selfreport create`.
Four more made GitHub writes there with no tent check:
PR-Review, `lym beam pr open`, `update` and `close`, `lym beam ready`, and pair teardown's pull-request close.
Their push fails at the proxy's `github` route with a way forward that does not apply,
and the `github-api` route allows no REST write.
This change makes each of them stop before its first GitHub write and name the step the operator runs from a host shell.

## What changes

- **PR-Review** halts `blocked` with the `HaltTented` halt kind inside a tent:
  - before it pushes the task branch, finds or opens the pull request, sets its title and body, marks it ready or waits on the review;
  - before it closes a recorded pull request when the landing no longer goes through one, keeping the record.

  A landing that merges its pull request at once still passes, since PR-Review writes nothing then and Finalize halts in its place.
  The reason names `lym loom step --until-stop` from a host shell in the task worktree, as Finalize's tented halt does.
  The halt is now one package function, `tentedHalt`, which both rows call;
  Finalize's reason keeps its `landing stop: ` prefix and PR-Review's has none, as with its other GitHub halts.
- **`lym beam pr open`, `update` and `close`** refuse inside a tent before any read, push or GitHub call.
  The refusal names the same verb run from a host shell.
  `landDeps` gains a `Tented` field, wired to `tenting.Inside`; nil reads as outside a tent.
- **`lym beam ready`** refuses inside a tent only at the point where, under `beam.pull_request` review, it would open the beam's pull request or push and update a recorded one.
  The refusal names `lym beam ready <slug>` from a host shell.
  A ready whose pull request already stands at the beam's head writes the ready record inside a tent as before.
- **`lym beam describe`** with a recorded pull request records the description, then gets `pr update`'s tented refusal for the update that follows.
- **Pair teardown** inside a tent leaves an open recorded pull request open.
  It still reads the status, then logs a warning naming the pull request's URL and `gh pr close` from a host shell.
  As with every other failure of that close, the teardown goes on.
- `docs/tenter-network.md`'s "What tenting disables" now lists these refusals.
  The paragraph saying only four writers refuse is gone.
- The package docs of `landingshed`, `beamcli` and `pairteardown`, and the doc comments of `Deps.Tented` and `HaltTented`, say the same.

## Design decisions

- **Refuse at the top of the `pr` verbs, and only at the write in `ready`.**
  `pr open`, `update` and `close` exist to write on GitHub, so a tented call has nothing left to do.
  `ready` also judges and writes the ready record,
  so it refuses only when the review mode makes it write on GitHub, and still flags a beam whose pull request needs nothing.
- **Pair teardown warns instead of refusing.**
  Its close was already best-effort, logging every failure and never stopping the teardown, so a tented close follows that rule.
  It reads the status first, through the `github-api` route, so the warning appears only for a pull request that is open.
- **PR-Review halts before its wait as well as before its first push.**
  The wait pushes gated heads and sets the pull request's title and body, so a review cannot run inside a tent at all.
  The host-shell `lym loom step --until-stop` then holds that shell for the whole review, since the wait has no timeout.

## To check by hand

- A tented PR-Review halt was driven only through the row's fakes.
  Run a task with `beam.pull_request` review inside a tent and confirm the run blocks at PR-Review with halt kind `tented`,
  and that `lym loom step --until-stop` from a host shell then pushes and opens the pull request.

## Merge danger

**Door:** two-way
**Blast radius:** landing
