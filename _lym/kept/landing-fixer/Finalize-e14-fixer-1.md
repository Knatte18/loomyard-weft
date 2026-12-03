verdict: fixed

## Parent changes

## Fixes

- 6e4aa021f hubgeom: list the beam on the board in the BeamModes tests — fixes `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue`. The board in both tests did not list `bm-beam`, so hubgeom walked it through `parentOfChain` as an entry head. Under the task's rule an entry's own files never decide `beam.window_placement`, so the beam's own `""` was passed over and the root's `same` won. The tests pin a beam's settings, so the board now lists `bm-beam` as an open beam project, whose place reads its own files. No expected value changed. The `internal/hubgeom` package passes in tier 2: 132 passed, 0 failed.
