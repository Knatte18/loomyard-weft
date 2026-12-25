```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens, meaning what the diff's changes force outside the lines it touches.

## List: per change, the affected set

1. **New farm mode `local-network`** (`LocalNetworkMode`, `runLocalNetworkMode`). Covered.
   - Covered: the dispatch in `RunMode`, the usage refusal in `refuseUnknownMode`, the `ModeArgs` doc, and the package docs of `farmserve` and `peerengine`.
   - The only spellers of the mode word are the host scripts and the two assertions in `peerengine_test.go`.
2. **`Discovery.Local` in WSL is now `HostNetwork`; `errHiddenByWindows` is removed.** Covered.
   - Nothing else refers to the removed error.
   - `internal/peercli/localnetwork.go` (`loginTo`, `addLocalNetwork`) passes the `CannotListen` and `CannotAnnounce` texts through unchanged.
   - `lym peer list` help (`internal/peercli/cli.go`) still holds.
   - No unchanged sentence in `docs/`, `pattern/` or the Go files still says WSL is hidden from the local network. The new own-user error says it, and there it is true.
3. **`FeedWayForward` now also answers for the local network.** Not covered in its own documentation, see finding 2.
   - Its other callers (`discovery.go` `refresh`, `internal/peercli/list.go` `feedWayForward`) are unaffected.
4. **`WindowsSetupRevision` 6 to 7.** Covered.
   - `LackingRootSteps` and the `start_test.go` and `join_test.go` rows use the constant.
   - `lym peer list` does name the lacking script (`internal/peercli/list.go:144-153`), so `docs/gate-farm.md:357` is true.
   - `statusFeedRevision` rightly stays at 4.
5. **The feed task's behaviour**: ten rounds, a 15-minute limit, no early exit without `tailscale`, and local network work. Partly covered.
   - Covered: `PATTERN-daemon-wakeups.md`, `docs/gate-farm.md:57-70`, and the script's introduction and ending.
   - `PATTERN-gate-farm.md:50`, "acts only on a running distribution", still holds.
   - Not covered: two texts that still say the script or task only feeds the tailnet status, see finding 1.
6. **New state files** `host-exchange.json` and `host-announcement.json`. Covered.
   - Covered: `netdirs` and `PATTERN-lym-files.md`.
   - I found no code that lists or cleans the peers directory by a closed set of names.
7. **New firewall rule and the use of UDP 42100 on the host.** Covered in `docs/gate-farm.md`. No other document lists the host's rules.
8. **Rule documents.** Covered.
   - `PATTERN-peer-join.md` is updated, and its index entry in `PATTERN.md` still holds.
   - The directive declares no PATTERN changes, so there is none to check for landing.
9. **Stencils.** None are changed, and I found none that describes this behaviour.
10. **Commit messages.** No `Pattern-Departure:` or `Loosened-Check:` trailer is present or needed. The messages make no measured or agreement claim. This is a feature, so no `Root-Cause:` trailer is due.

## Findings

1. **NIT, consistency**, `lymnet/peerengine/setuprecord.go:39`
   - Summary: the doc of `SetupRecord.Farm` still speaks of "the script that only feeds the tailnet status". That script now also listens on the local network.
   - The diff corrected the same phrase at `windowssetup.go:205-206` and left this one.
   - The message at `lymnet/peerengine/windowshost.go:352` has the same gap. It says the task "hands WSL the tailnet status each minute", also on a host with no `tailscale`, where the task's only work is now the local network.
   - Fix: reword both to cover what the task does now.
   - Evidence: `setuprecord.go:39`; `windowshost.go:352`; `windowshost.go:109` (`Send-Status` returns without `tailscale`) and `windowshost.go:72` (`Update-LocalNetwork` runs all the same).

2. **NIT, consistency**, `lymnet/peerservice/discovery.go:398`
   - Summary: `FeedWayForward`'s doc says it returns how a distribution "with no tailscale of its own gets a tailnet status again". `lymnet/peerservice/doc.go:25` says it words "how to get the feed back".
   - `HostNetwork.lastExchange` now returns the same text for a host that has not announced or listened, also in a distribution that has its own `tailscale`.
   - The advice itself is right for that case; only its stated purpose is stale.
   - Fix: have both comments say it is how the Windows host's script is brought to serve the distribution again.
   - Evidence: `discovery.go:398-407`; `peerservice/doc.go:25`; `hostnetwork.go:148-149`; `lymnet/farmserve/peerservice.go:406-407` (`HostNetwork` is chosen for every WSL distribution).

## Tool calls

1. Searched for every use of the feed mode, its file and its timing wording. My context held only the uses of the Go symbols the diff changed.
2. Read `docs/gate-farm.md` 268-293, 552-570 and 733-770, plus passages of `PATTERN-daemon-wakeups.md`, `PATTERN-lym-files.md`, `docs/overview.md` and `daemonwakeups_test.go`. My context held only their diffs or single grep lines.
3. Read the `peer`, `join` and `list` help in `internal/peercli/cli.go` and listed the documents that mention WSL. The help text was not in context.
4. Searched for readers of the peers directory and leftover "only feeds" wording, and read `internal/peercli/list.go` 60-82. The set of state-file readers was not in context.
5. Searched for the callers of `LackingRootSteps` in `internal/peercli`, to check the claim at `docs/gate-farm.md:357`. My context showed only its definition.

I created no throwaway repository.
