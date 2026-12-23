# Remove `lym tenter`, `internal/tenting` and every check for a tent

LoomYard drops all tenting.
Earlier changes removed the tent around LLM sessions and around the code lym runs in a worktree.
This change removes what was left, and builds nothing in its place.
The removed code stays readable at the tag `before-tenting-removal`.

## What goes

- `lym tenter`, `internal/tenting`, `internal/testkit/tenterkit` and the tenter module in `go.mod` and `go.sum`.
- The host git policy in `internal/fabriccli` and `internal/fabricengine`, and the freeze in `internal/gitexec`:
  a git child now runs directly, not under `lym tenter freeze`.
- Every refusal or other route a command took inside a tent, in the board, beam, landing, GitHub, gate, farm,
  machine, peer and selfreport code.
- creel's judgement of whether a sender is tented, the mail it refused for that,
  and the daily byte budget on such a sender's Slack posts.
- `shuttleengine.Revival`, which unwrapped stored pane lines, and the read of transcripts under `claude-tent`.
- `PATTERN-tent-exits`, and the passages on tents in the other `pattern/` entries, the docs and the command help.
  Its rule on where the token files lie, and how older ones move there, now stands in `PATTERN-lym-files`.

## What stays

- `internal/gitexec`'s overrides of the hooks directory, `core.fsmonitor` and the programs a repository's config names.
- The refusal of executable and sourced-file keys in a worktree's config, and the go command pins in `internal/gocmdenv`.
- `internal/autorunfiles`, since the landing check on editor and direnv files uses it.
- A `_tenter/` directory in a hub's Bolt checkout: lym neither reads nor changes it.
- Research records, benchmarks and the design drawings, unchanged.

## Decisions to know

- `creel.tented_slack_daily_bytes` is a retired key, as `shuttle.tenting` is: a config that sets it loads, and nothing reads it.
- `lym creel post --parent` is always resolved by the client, which was already so outside a tent.
- The farm listener no longer reads the caller's network namespace, so it takes a gate call from any namespace.
  It still refuses a caller whose process has exited.
  When it cannot read the caller at all, it logs a warning and goes on, where it used to refuse.
- A skipped test on the farm no longer counts as lacking a host capability for the reasons only tent tests gave:
  the approval store, a layer tenter does not enforce, `dev.tty.legacy_tiocsti` and an unprivileged network namespace.
- `lymnet/farmlisten/socketmessages_test.go` is a new test file.
  It keeps the cases on malformed and unexpected socket messages that stood only in the deleted tent test.

Limits on state that an older build left:

- A stored pane line wrapped in `lym tenter run` is no longer unwrapped, so reviving it fails. Start such a strand anew.
- A session recorded only under a `claude-tent` config directory is no longer found, so it cannot be resumed.
- While builds are mixed, mail that an older build marked as from a tented sender may be dropped or left unconfirmed.
  This holds across hubs and across machines.

## To check by hand

No tests were run on this change: it was built and vetted, with the integration files too.

- No strand worth keeping still has a pane line that starts with `lym tenter run` before this build is installed.
- `TestPeerLinkFlows` in `internal/gatecli` still holds a hub's session until the pairing's listener starts.
  The hold was there because of the tent check, so it may no longer be needed.

## Merge danger

**Door:** one-way
**Blast radius:** hub

`lym config reconcile` drops the retired key from a hub's config, so a revert does not bring back a budget the hub had set.
