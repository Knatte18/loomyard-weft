```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: for each change in the diff, what outside its lines calls, reads, asserts or describes it, and whether the diff leaves any of that wrong. I found one LOW finding.

**What each change touches, and whether it is covered**

1. **`Renderer.read` reads without the lock first, and falls back to the locked read** (`internal/heddleengine/render.go:179-206`).
   - Callers `Render`, `Show`, `Passages` and `FileEntries` (render.go:95, 395, 442, 463) keep their signatures and error shape. Covered.
   - The session-launch reader `cmd/lym/passagereader.go:15-45` behaves the same; its test (`passagereader_test.go:65`) passes in a literal error string. Covered.
   - Test `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole` (render_test.go:695) is renamed for the new behaviour and checks both the whole-store path and the blank-store fallback. Covered.
   - Test `ReadWaitsForTheBoltLock` (render_test.go:738) removes `heddle.json` first, so it still drives the locked path its name states. Covered.
   - CLI step `RenderRefusesWhileTheBoltLockIsHeldOverAnAbsentStore` (cli_integration_test.go:414) is renamed and removes the store first. Covered.
   - The CLI step at cli_integration_test.go:337 holds the lock for the write path (`saveLocked`), which the diff leaves alone. Covered.
   - The `Render` doc line "The lock wait running out fails the render before it writes anything" (render.go:82) is still true on the fallback. Covered.
   - The `Renderer` field doc at render.go:67 says "BoltLockWait is how long a read waits for the Bolt write lock". It is now stale: only a read whose store is not whole waits. Finding F1.
   - `DefaultBoltLockWait` doc (render.go:27) says "how long a render waits for the Bolt write lock". The wait still applies on the fallback, so it stands. Covered.
2. **`loadFile` now also returns `whole`** (store.go:202-217).
   - Callers `Load` (store.go:197), `LoadOverrides` (override.go:22) and `readLayers` are all updated.
   - `Load`'s users outside the read path are `verbs.go:470` and `replayer.go:87`. Their behaviour is unchanged. Covered.
3. **`ReadLayers` now wraps the new `readLayers`** (shipped.go:183-206).
   - External callers `verbs.go:150,186` (list, get), `orchprompt.go:73` and `overview.go:93` get the same `Layers` and the same override-warning behaviour. Covered.
4. **Repository rules.**
   - `pattern/PATTERN-heddle-instructions.md` and `internal/heddleengine/doc.go` say nothing about read locking. Covered.
   - The heddlecli `doc.go` and `cli.go` Long-text lock wording covers writes only (cli.go:71, doc.go:32-46), which the diff leaves alone. Covered.
   - The directive declares no PATTERN changes, so there is nothing to land.
5. **Commit message.**
   - The `Root-Cause:` trailer is present. There is no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The old test row asserted that a render over a whole store fails while the lock is held. The new row asserts the opposite on purpose, as the goal asks. That is a behaviour change, not a loosened check. The refusal is still asserted over a blank or absent store. Covered.

**Findings**

- **F1.** Severity LOW, class `consistency`, location `internal/heddleengine/render.go:67`.
  The `Renderer` field doc still says every read waits for the Bolt write lock. After this diff only a read whose store is not whole waits, so the doc no longer matches the contract that `read` (render.go:179-184) now describes.
  Evidence: render.go:67, "BoltLockWait is how long a read waits for the Bolt write lock, zero meaning DefaultBoltLockWait."; render.go:186-188, the lock-free early return.

**Tool calls**

- grep of heddleengine, heddlecli, passagereader, `pattern/`, `PATTERN.md` and `docs/` for lock wording: to find docs, comments and tests describing the read lock, which my context did not hold.
- Read of render_test.go:725-790, plus lock grep in both `doc.go` files and the heddle pattern file, plus cli.go Long text: to check the unchanged `ReadWaitsForTheBoltLock` test and the package docs, which my context did not hold.
- grep for wait and lock wording in heddlecli verbs, both `doc.go` files and seam.go, plus pattern grep for heddle reads: to find verb help text and pattern text about reads, which my context did not hold.
- grep of heddle tests for `BoardWriteLockFile` and "stayed locked", plus cli_integration_test.go:414-440: to find every test that holds the Bolt lock or asserts its message, which my context did not hold.

I created no throwaway repository.
