fix-proposal lens: I checked the proposals behind F1–F4, which the fixer carried out as proposed. One finding.

**MEDIUM: F1's re-pin also changes sessions reed did not create**
- **Changed text:** `repinSessionLineCountsLocked` in `internal/reedengine/bindings.go`, which lists sessions with `list-sessions -F "#{status}\t#{session_name}"`. Also the summary sentence that says the re-pin "sets every session an older build pinned to three status lines to four".
- **Case:** a hub server's starter sources an operator tmux config, and that config creates a session with its own `status 2` or `status 3`. On the first reed op of a new build, the stale re-pin lists that session too. Its status is neither `4` nor `on`/`off`, so the fix pins it to `status 4`. Reed's four-line bar then takes over a session the operator configured.
- **Why the proposal is wrong:** the review relied on the `#{status}` filter to keep such sessions unchanged ("keeps the fix safe either way"). That filter only skips `on` and `off`, not a count the operator set. The code shows such sessions exist on a hub server:
  - `internal/reedengine/overlay.go:184-185`: "Off Windows it lists only reed's sessions. When the server's starter sourced an operator tmux config, a session that config creates is not listed."
  - `listSessionsVia` (`overlay.go:218`) builds its listing from `listSessionsArgv(runtime.GOOS, …)`, which filters for reed's own sessions. The new listing skips that filter.
- **Change:** build the listing with `listSessionsArgv(runtime.GOOS, "#{status}\t#{session_name}")`, so only reed's sessions are re-pinned. Add a fake-listing row showing that a session outside reed's filter is left alone, if the fake can express the filter.

F2: the recordings are byte-identical to a real `TestRecordings_RealTmux -tmuxrec.write` run. F3: the overview sentence matches the autonomy buttons the diff describes. F4: I traced a revert, whose commit time is after this build's, so its stale re-pin runs. It pins only `status-format[0..2]` and leaves `status-format[3]` and each session's `status 4`, so the added sentence about the duplicated action row holds.

I created no throwaway repository.

Tool calls:
- `sed -n 182,215p internal/reedengine/overlay.go`: whether a hub server can hold sessions reed did not make. My context had only the `exactSession*` helpers from that file.
- `sed -n 215,245p internal/reedengine/overlay.go`: how `ListSessions` filters its listing, to compare it with the new unfiltered listing.
