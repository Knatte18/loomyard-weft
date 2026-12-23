# Remove tenting: `lym tenter`, `internal/tenting` and in-tent checks

LoomYard drops tenting; a new tenter is designed in a repository of its own that knows nothing of LoomYard.
This removes what was left of it here, and builds nothing in its place.
The removed code stays readable at the tag `before-tenting-removal`.

## What goes

- `internal/tenting`, `lym tenter` and the `github.com/Knatte18/tenter` module.
- Every check of whether lym runs inside a tent, with the refusals and reduced behaviour it selected:
  skipped pushes and daemon starts, the GitHub proxy route, the `lym fabric` guard,
  and the halts and refusals of pull-request, intake-close, release-key, peer and `selfreport` verbs.
- The rules on mail from a tented sender and the daily Slack budget of tented senders, with `PATTERN-tent-exits`.
- The passages on tents in docs, PATTERN entries and command help.

Apart from the git change below, commands behave as they did outside a tent.

## A protection lost outside a tent

While a tenter start that checks git trees was registered, git calls made outside a tent ran under `lym tenter freeze`,
which froze and checked that start and could refuse the call.
git now always runs directly, under the overrides listed below.

## What stays

- `internal/gitexec` still overrides the hooks directory, `core.fsmonitor` and the programs a repository's config names.
- `internal/autorunfiles` stays, since `lym loom autorun-approve` and Finalize use it.
- `creel.tented_slack_daily_bytes` is now a retired key, as `shuttle.tenting` already was, so a config file holding it still loads.

## Decisions to know

- The config category `confinement` is removed, since the Slack budget key was what it classified.
- The farm listener no longer compares network namespaces.
  It still refuses a lease or repin from a caller that has exited or that it cannot read.
- A passing farm run no longer reruns locally a test skipped for a reason only tent support gave.

## What an older build leaves behind

- A stored pane line that starts `lym tenter run` is no longer unwrapped on resume or relaunch,
  so such a strand has to be removed and added anew.
- Transcripts under the `claude-tent` directory of lym's per-user state directory are no longer read.
- A cross-machine Slack message whose envelope ends `tented=1`, from a machine not yet updated, no longer parses.
- A `_tenter/` directory in a Bolt checkout is ignored and left in place.

## To check

- The farm listener must not serve a lease or repin to a caller it cannot read
  (`serveClient` and `exitedPeerRefusal` in `lymnet/farmlisten/socket.go`).
  The code refuses both; read it by hand, since no test makes that socket read fail.
- Before updating a machine, check that none of its hubs holds a strand started under `lym tenter run`.

## Merge danger

**Door:** two-way
**Blast radius:** lym
