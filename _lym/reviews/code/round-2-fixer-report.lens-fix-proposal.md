Fix-proposal lens on F1, the machine-wide landing mark: two LOW findings, no BLOCKING or MEDIUM.

**LOW 1 — a run that drops out of the read for a tick and comes back marks a trim due again.**
- Changed text: `markMachineLandings` (`internal/dobbyengine/cachetrim.go`) rebuilds `SeenLandings` as exactly the slugs of the current read.
- Case: `battenRunsWhere` leaves a run out with a Warn when its seed, parent or status does not read for a tick.
  `MachineLandings` then omits that run's slug, and its slug leaves the seen set.
  When the record reads again the slug counts as fresh and sets `LandedSince`.
- Effect: one spurious trim after the six-hour gap. The trim only removes cache entries unused for a day, so the harm is small.

**LOW 2 — a state record that was already baselined has an empty seen set, so every existing landing marks a trim on first read.**
- Changed text: the `!s.LandingsBaselined` argument passed to `markMachineLandings` in `tidy.go`.
- Case: a record written by the earlier commit of this branch, with `LandingsBaselined` true and no `seen_landings`.
  The result is one extra trim, once, only on a dobby that ran the earlier build.

Checked, no finding: seen set kept at trim start, mark applied before the tidy early return, first baseline, other writers of `CacheTrim`, `MachineLandings` unset.
Noted, not a finding: each prime tick reads every batten run's seed, parent and status twice.

Further tool calls (1): `grep` for `CacheTrim` and `SeenLandings` across non-test Go files, plus `ReadState` in `state.go`.

No throwaway repositories created.
