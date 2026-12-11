verdict: fixed

## Parent changes

## Fixes

- ef51828c6 — the new `shedrecipe.Env.GuardCommand` seam was left nil: `envkit.FullEnv` now fills it with a lookup that answers no call (fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths`), and battencli's `intentionallyNil` lists it as a loom-only seam (fixes `TestWire_EverySeamFilled`); tier 2 of both packages passes.
