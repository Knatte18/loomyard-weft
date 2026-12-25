```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Sets left unchecked: none. F7 and F8 were checked from context and the searches below.

Findings:

1. **LOW** — the F6 change (`setuprecord.go` comment and the install message) has a twin left as it was.
   - `lymnet/peerengine/setup.go:57`, the doc of `RootSteps.Farm`, still says: "Without it the script only hands the distribution the host's tailnet status and points the discovery port at it."
   - That script now also stands in for WSL on the local network, which is the stale claim F6 corrected on `SetupRecord.Farm`.
   - Other descriptions of the feed script already mention the local network: `windowssetup.go:43-44` and `:61-64`, `doc.go:117-119`, and `windowshost.go:3`.

The rest agrees:
- The `hostScriptLog` to `HostScriptLog` rename has no leftover use.
- The log path in the new `lastExchange` text matches `docs/gate-farm.md` and `internal/peercli/cli.go:320`.

Tool calls, none of them covered by my context:
1. Grep for tailnet-status and feed phrasings across `lymnet`, `internal` and the docs, to rerun F6's search.
2. Grep for `FeedWayForward`, `HostScriptLog`, `farm.log` and the stale-exchange message, to cover the F2 and F7 sets.
3. Grep with surrounding lines in `setup.go`, `windowssetup.go`, `doc.go`, `cli.go` and `list.go`, for the context of the hits.
4. Read of `windowssetup.go:60-71`, to see whether the feed script's header mentions the local network.

I created no throwaway repositories.
