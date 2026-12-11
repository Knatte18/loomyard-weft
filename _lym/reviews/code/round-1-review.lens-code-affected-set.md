```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked what calls, reads, asserts or describes it.

**Per change: the set found, and whether it is covered**

1. **New `releaseUnparkedRaddleParts`, called from `boardCriticalSectionRollingBack`.** It releases filed drafts when a write lifts their park, and refuses while the raddle store is unreadable.
   - Callers: one, at `board.go:207`. Covered.
   - `applyDraftRule` (`draft.go:32`) takes the slugs through `released`. Covered.
   - `stampReleases` and `releases` (`queue.go:81,98`) stamp the release, since before was draft and after is queued. Covered.
   - `checkParkedReleases` (`park.go:96`) reads the parks in after, so the released task passes. Covered.
   - Existing park tests that lift a park (`park_test.go:72,77,87,129`) use no raddle store, so `ReadRaddleStore` returns an empty store and nil (`raddlestore.go:214`). The new refusal cannot fire on them. Covered.
   - The refusal's way forward rests on the wrapped `storeErr`. `ReadRaddleStore` names the `git checkout` restore for a store.json it cannot read or decode, but not for a `ReadDir` failure (`raddlestore.go:218`). `checkNewSlugs` already uses the same wrapping. `PATTERN-refusal-way-forward` names webster, shed or loom refusals, and this is a board refusal, so it is no finding.
2. **Doc comments on the board write path** (`board.go:110-111`, `boardengine/doc.go:315-317,484`, `FileRaddle` doc at `raddlefile.go:106-108`). They match the code, apart from the beam-shape window, which is outside this lens.
3. **`offerDrafts` doc** (`autonomyengine/release.go:186-188`).
   - Sibling `autonomyengine/doc.go:66` ("It skips a parked draft, and a draft the raddle store lists as filed.") is still true. Covered.
   - `docs/overview.md:2427-2429` ("bar one the raddle store lists as filed") is still true. Covered.
4. **`raddleFiledNotice` text** (`loomshed/raddlefile.go:615`). No test, fixture or stencil asserts the old or new wording: a grep for "bar one under a park" finds only the three changed lines. Covered, with nothing left stale.
5. **loomshed package doc and `Call` doc** (`loomshed/doc.go:193-194`, `raddlefile.go:131`). No other doc, spec or stencil describes a parked raddle part as needing a hand release. I grepped `docs/overview.md`, `contracts/specs` and `contracts/stencils` for raddle plus park, release or draft: no hits. Covered.
6. **Repository rules.**
   - `PATTERN-file-length`: `board.go` is 814 lines and `raddlefile.go` 463, both under the 1000 cap.
   - `PATTERN-sole-parsers`: store.json is read only through `ReadRaddleStore` and `ParseRaddleStoreEntry`.
   - No PATTERN changes are declared, so there is nothing to land.
7. **Commit messages and departures.** The one commit (`0982480`) carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and needs none: the task is an enhancement and no assertion was loosened. Its claims match the diff.
8. **Stencil wording.** The diff changes no stencil.

**Findings**

None. Every member of the affected set the diff touches is either updated or still accurate. No throwaway repositories were created.

Tool calls:
1. A grep for the notice wording and a list of raddle-related docs, because the manifest did not cover tests, fixtures or docs outside the diff that might pin the notice text.
2. A grep for filed-draft prose across the repository, for unreadable-store tests and for park-lift tests, to find docs and tests that read the changed behaviour.
3. A read of `docs/overview.md:2405-2445` and `autonomyengine/doc.go:55-75`, because the second call named them and the manifest had not read them.
4. A grep of `docs/overview.md` and `contracts` for raddle plus park or release prose, to confirm that no doc or stencil outside the diff still describes a hand release.
