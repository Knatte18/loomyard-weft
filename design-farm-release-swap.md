# Let the farm pin a release key and swap its server only to a verified, newer release

`farm-release-swap` · Task · feature, farm, gate, docs, heddle, pattern · running · Plan-Burler-Review

Decision record: [Sketch](decision-farm-release-swap.md)

Takes: release-sign-install's lymrelease API, farmwire Hello serial fields with the offer and fetch frames, and the listener's offer handling and install. The record's D4, D5 and D8 whole: the farm's pin taken from the first linked listener, the repin frame and lym gate farm start --repin, the listener's serial report and push and its refusal to push a refused serial, the farm's verify, pending store, swap through today's update path, Hello serials, offer and binary fetch, the refused records and the previous-binary rules with the start script's fallbacks; D5's end of the listener sending its farm server, the farm refusing an update that is no newer verified release, the start script running the installed or previous release and fetching nothing, the old-frames migration by a listener holding a verified release, and the down reasons naming the two builds or the dev build; D8's glossary lines.
Delivers: A farm that holds one pin and one stored release, swaps only to a verified newer release, offers it to every connected listener, and whose start script no longer replaces a server that runs a release; listeners that push a newer release, repin on lym gate farm start --repin and no longer send their farm server otherwise; the tier 1 tests of the record; docs/gate-farm.md stating the swap rule; the glossary release lines; PATTERN-lym-release in PATTERN.md and its background file.
Exports: farmwire's listener-serial, release push and repin frames: sent by farmlisten and read by farmserve in this part. The --repin flag of lym gate farm start: run by the operator and marking the listener in gatecli in this part. A `lym farm` subcommand, if the start script needs one to write the refused record: run by the start script gatecli renders in this part.

## The farm runs lym, not lymfarm

The decision record predates ea21839df, which retired `cmd/lymfarm`: the farm now runs `lym farm serve`, and a release carries `lym` and the plugin alone.
Read every `lymfarm` in the record as the farm's `lym`, its build id the SHA-256 of that `lym`, and "both binaries" as `lym`.
Record this correction with `lym loom decision add` before the plan.

The part changes these packages:

- internal/farmserve (about 1250 changed lines)
- internal/farmlisten (about 350 changed lines)
- internal/farmwire (about 100 changed lines)
- internal/gatecli (about 400 changed lines)
- the `lym farm` command in internal (about 40 changed lines)
- docs (about 60 changed lines)
- internal/heddleengine (about 4 changed lines)
- pattern (about 44 changed lines)
