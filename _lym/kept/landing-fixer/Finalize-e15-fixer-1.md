verdict: fixed

## Parent changes

## Fixes

- `39e10b269` — `TestHubIntakeDeps_ReadsTheBoard` in `internal/beamcli` expected a note filed by a beam's own run in the root. The decision record puts it in that beam's project, so the test now expects `ParentBeam` to be the beam. The code is unchanged, and the test passes in tier 2.
