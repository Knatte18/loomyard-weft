Finding 1, LOW, no test covers the any-parent read.
- Changed text: `battencli.MachineLandings` in `internal/battencli/dobbyreads.go:614-628`.
- F1's premise is that landings into a beam on the machine must count, and this function is the only place that reads across every parent.
- No test reached it: the engine test fakes the seam, and the existing beamcli tests cover only the name wrapper and `DobbyLandings`.
- If `MachineLandings` were narrowed back to the prime's own geometry, no test would fail.

The rest of the set is covered: the only writer of `LandedSince` is `markMachineLandings`; the only reset of `CacheTrim` keeps `SeenLandings`; the prime is the only site that sets `MachineLandings`; `doc.go` and `docs/overview.md` both state the any-beam rule.

Calls made: one `grep -rn` over `.go`, `.md` and `.yaml` files for `LandedSince`, `CacheTrim`, `SeenLandings`, `MachineLandings` and `landed_since"`.

No throwaway repositories created.
