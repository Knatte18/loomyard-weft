```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

1. **MEDIUM**: `08-release-install.md`, the new pre-step check and step 1. The temporary `lym` copy has no removal when steps 1 and 5 are skipped.
   - The copy is now made beside `Machine.LymBinary` "before any step and for skipped steps' parts too".
   - The card removes it only on a mismatch or in step 1's failure branches.
   - When the installed `lym` already hashes to the manifest's value, steps 1 and 5 are both skipped. A completed install then leaves a `lym`-sized file beside the binary.
   - The old text made the copy inside step 1, so skipping that step made none.

2. **LOW**: `09-listener-release.md`, the rewritten test paragraph and the Create list. `TestAnOfferedReleaseIsInstalled` now holds only rows where nothing is installed (serials and identity, dev build, other key, abandoned fetch).
   - The install row moved to `TestAProbedReleaseIsInstalled`, so the tier0 name states a behaviour the test no longer checks.
   - Nothing in cards 1, 3, 10 or 12 cites the name, so renaming it touches card 9 alone.

The other places I checked agree with the change: the overview's tier0 sum, card 10's `Release` wiring, card 8's "neither reaches `RunProbe`" and card 4's allowlist sentence.

Tool calls:
- One `grep` over cards 01, 03, 10 and 12 for probe, test-name, allowlist and stencil references: the parent had not read those cards.
