verdict: fixed

## Parent changes

## Fixes

- `6f7e433b3` stops the `internal/planglyph` test binary from passing the gate's 4096 MB memory limit, the only failure of the landing gate (`verify-15.log`: killed at 4206 MB, with 48 `compile` processes). In `TestGlyphChain_OverOneRealRepository/typed_caller_coverage`, each parallel case runs its own `go list`, and over an empty build cache they all compiled the standard library at once. One load now fills the cache before the parallel cases start. No assertion changed. Measured on septim over an empty cache, the peak fell from 4044 MB to 647 MB, and the most `compile` processes at once from 88 to 9. The whole package then passed in tier2 on septim, 775 of 775 tests; its first run passed the CPU baseline and the gate's own re-run came in within it. The full finalize gate was not run again after the fix.
