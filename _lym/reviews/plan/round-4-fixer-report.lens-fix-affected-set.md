```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: re-ran the set searches for F28 and F29 (`apt-get install` sites, `gate.farm.packages` cards, `farmInstallCommand` callers). The card 6 site list misses members of the set.

**1. MEDIUM — card 6 site list, `_lym/plan/06-package-lines-name-peer-start.md:28`.**
- The card says its list is the grep hits that name a hub's packages. Two hits that fit that description are not in it:
  - `internal/langtable/langtable.go:346`, the `SystemPackages` field comment: "The root step is `sudo apt-get install --no-install-recommends <packages>`".
  - `lymnet/farmserve/language.go:194`, the `systemPackages` doc comment, which says the same.
- Both comments are the toolchain-library case the F29 ruling changes. The offer and the peer setup script now carry these packages, so each comment is stale in the same way as `FarmConfig.Packages`' comment, which the card does edit.
- Neither file is in card 6's **Edit:**, and neither is in the card's list of lines.
- Fix: add `internal/langtable#Farm` (the struct holding `SystemPackages`) and `lymnet/farmserve#language.systemPackages` to **Edit:** and to the list.

**2. LOW — card 6 test list, `_lym/plan/06-package-lines-name-peer-start.md:34`.**
- The card names `TestFarmLackingWarning` and `TestFarmPair`, but `apt-get install` is asserted in more places:
  - `internal/gatecli/farm_test.go:975` is probably in `TestFarmLackingWarning`; I did not confirm that.
  - `internal/gatecli/pair_integration_linux_test.go:285,290` sits in `TestFarmPair`, which starts at line 126, so it is covered.
  - `lymnet/farmserve/provision.go:321` builds the lacking-package refusal text (`machine.provision`). A farmserve test may assert it, and I did not search `lymnet` test files.
- This is a check on the card's own grep, not a confirmed miss.

**3. LOW — docs outside card 6, `docs/gate-farm.md:545`, `docs/rust-hub.md:198`, `docs/languages.md:172`.**
- Each still tells the operator to run the hand-run `sudo apt-get install` for a hub's packages.
- No plan card names `rust-hub.md` or `languages.md`; the grep over `_lym/plan/*.md` finds neither. Card 13 covers `docs/gate-farm.md` under D18.
- With choice (b), `rust-hub.md:198` (`gcc libc6-dev`) and `languages.md:172` go stale, because `lym peer start` now installs those libraries.
- Card 6 limits its grep to `--include=*.go --include=*.yaml`, so it never sees these docs. Whether card 13 should take them is for the parent to decide.

**Checked and covered:**
- `farmInstallCommand` has two callers, `farmlacking.go:54` and `pair.go:304`. Card 6 reaches both through the function and through `runFarmPair` and `farmLackingWarning`.
- The `gate.farm.packages` sites in cards 2 and 7 all carry the amended definition.
- Card 11 carries it by reference.
- Cards 5, 8 and 10 never name `gate.farm.packages`.
- I did not rerun F25 (card 9's test ref), F26 (card 9's `InWSL` wording), F27 or F30 (card 12's helper and orch address). They are single-site edits, not sets.

Throwaway repositories: none created.

Tool calls:
1. grep `gate.farm.packages` in the plan cards, and `farmInstallCommand`/`apt-get install` across `internal`, `lymnet` and `docs`, to rerun F28's and F29's sets (my context lacked the code).
2. grep the plan cards for the doc and language file names, plus a read of `langtable.go` lines 340-348 and `language.go` lines 190-196, to check that the two code hits are uncovered and match the stale text, and a grep of the `TestFarmPair` location.
