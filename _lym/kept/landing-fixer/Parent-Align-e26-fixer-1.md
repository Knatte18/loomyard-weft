verdict: fixed

## Parent changes

- f33f06d4d (Refuse a creel post whose claimed sender does not match its peer): creel's daemon now checks a tented, or paneless program or EXTERNAL, sender's pane against the strand identity records, through the new `Tenting.PlacedPanes` seam filled in `internal/creelcli/tenting.go`. The check runs in the daemon, exempts the broker's verbs, deliver and confirm, and reads the identity records D2 and D3 already treat as the trusted placement source. It agrees with D1, D3 and D6, since the creel client still makes no reed read inside a tent, so there is no conflict.
- 4195a476c (Autonomy: move halts and full cells, add per-cell overrides): reshapes `stopclass.Decide` to take a `Reading`, adds per-cell autonomy overrides, and drops the Slack turn-end relay, touching `internal/orchroute/runpost.go`, `internal/loomcli`, `internal/shedarbiter`, `internal/sheddriver`, `internal/shedadapters` and `docs/overview.md` only in the autonomy rows and call sites. None of these touch the reed-access seam, the broker client, the tented join or the creel and reed rows the record governs. The merged tree builds, so there is no conflict.

## Fixes

- 7364a4ef3: `TestClient_SpeaksTheBrokerVerbs` in `internal/strandbroker/client_test.go`, which a card of this task added, called `t.Parallel()` before `tiergate.Require(t, 0)`, so `TestTierTags_OneTierPerTestFile` failed. The fix swaps the two calls. The guard test and both packages pass under tier0. The failure came from the task's own test and not from a parent change: the guard is a `//lym:only` parent-align test that had not run on the task branch before.
