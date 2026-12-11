# Stop PR-Review, beam PR verbs and teardown GitHub writes inside a tent

PR-Review, `lym beam pr open`, `update` and `close`, `lym beam ready` and pair teardown's pull-request close
had no tent check.
Inside a tent a push failed at the proxy's `github` route with a way forward that did not apply,
and a REST write went to the `github-api` route, which allows none.
Each now stops before its first GitHub write and names the step the operator runs from a host shell,
as Finalize already did.

## What changes

- **PR-Review** halts `blocked` with the `HaltTented` kind inside a tent:
  - on a landing that goes through a reviewed pull request, before it pushes, writes on GitHub or starts the review wait;
  - on a landing that goes through no pull request, only when the recorded one is open and would have to be closed.
    The record is kept.
    A merged or closed one is dropped as outside a tent.

  A landing that merges its pull request at once still passes PR-Review, and Finalize halts in its place.
  The reason names `lym loom step --until-stop` from a host shell in the task worktree.
  Finalize and PR-Review now share one `tentedHalt` function.
- **`lym beam pr open`, `update` and `close`** refuse before any read, push or GitHub call,
  naming the same verb run from a host shell.
- **`lym beam ready`** refuses only where, under `beam.pull_request` review,
  it would open the beam's pull request or push and update the recorded one.
  A beam whose pull request already stands at its head is still marked ready inside a tent.
- **`lym beam describe`** with a recorded pull request records the description,
  then fails with `pr update`'s tented refusal.
- **Pair teardown** leaves an open recorded pull request open,
  logs a warning with its URL and `gh pr close`, and carries on.
- **The run's pull request record** is committed but not pushed inside a tent; the pair's next push carries it.
  This covers PR-Review's record commits and `pr-continue`'s.
- `docs/tenter-network.md`, the package docs and the doc comments are updated to match,
  except for one comment named under "To check by hand".

## Design decisions

- **The `pr` verbs refuse at the top, `ready` only at the write.**
  The `pr` verbs exist to write on GitHub, while `ready` can finish without a write.
- **Pair teardown warns instead of refusing.**
  Its close was already best-effort and never stopped a teardown.
  It still reads the status, so it warns only about a pull request that is open.
- **PR-Review halts on the whole review path**, whatever state a recorded pull request is in,
  because the push and the wait's later pushes and edits are all GitHub writes.
  The host-shell `lym loom step --until-stop` then runs the review from that shell.
- **The record push is skipped, not attempted.**
  A tent refuses every push, and that refusal is not one a caller retries.

## To check by hand

- No tented behaviour here was run inside a real tent; the tests stand in for the tent check.
  Run a task with `beam.pull_request` review inside a tent and confirm it blocks at PR-Review with halt kind `tented`,
  and that `lym loom step --until-stop` from a host shell then pushes and opens the pull request.
- The doc comment on `pullRequestRecordCommitter` in `internal/loomcli/landingdeps.go` is wrong:
  it says that inside a tent the function "commits and pushes nothing".
  The code commits and skips only the push.

## Merge danger

**Door:** two-way
**Blast radius:** landing
