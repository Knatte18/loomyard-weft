---
dispositions:
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: ruling
    reason: "The parent recorded choice (b) with lym loom decision add: an offer carries the toolchain library packages too. Carried out in cards 2, 6, 7 and 11, plus the docs named in card 13."
  - id: F30
    disposition: fixed
---

# Round 4 fixer-report

## Changes

- F25: card 9's **Edit:** list names `lymnet/farmserve_test#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists`.
- F26: card 9's Intent describes `InWSL` with the `WSL_DISTRO_NAME`, `WSLInterop` and kernel-release checks, and says `peerservice` declares the release path and the mark itself.
- F27: card 12's **Uses:** gains `internal/peercli#lackingRootSteps`, and its Intent reads the lacking root steps through that helper with `farmUserPending` false.
- F28: card 6's **Edit:** gains `internal/gatecli#farmInstallCommand`, and its Intent and list of lines say the reworded way forward replaces what that function returns, which both lacking lines call.
- F30: card 12's Intent names `lym creel post <machine>::<shortname>:orch "<text>"`, composed with `agentname.FormatMachineAddress` and `agentname.RoleOrch`, and its **Uses:** gains both.
- F29 (ruling, choice b):
  - Card 2: `OfferHub.Packages` is `gate.farm.packages` plus the `SystemPackages` of the hub's farm language and of `gate.farm.toolchains`' languages, read through `Config.Languages.FarmOf`.
    `linkedHub.Packages` and `runOffer`'s hubs follow it, and the `checkPackages` refusal names the package and where to correct it.
  - Card 7: `Hub.Packages` and the reader carry the same definition, and the stand-in set `one` gains `libunwind8`, with the contract test's hub of `one` on a shipped farm language whose row names it.
  - Card 11: the confirm text shows each hub's packages including the toolchain libraries.
  - Card 6: its Intent says the offer's packages include the libraries, so no line keeps the hand-run command.
- Self-check findings, judged below, changed cards 2, 6, 7, 11 and 13: the live-hub rows of cards 2 and 11 name a farm language with no `SystemPackages`, card 2 gains a row with one, card 6 gains the two `SystemPackages` comments, card 13 gains `docs/rust-hub.md` and `docs/languages.md`.

- Gate findings, fixed after the self-check:
  - card 6's **After:** gains `2-offer-public-data`, and card 11's gains `2-offer-public-data` and `7-hub-facts-reader`, since their Intents name those cards;
  - card 6 lists `internal/langtable/doc.go` under **Uses:**, since the card edits a comment in `internal/langtable` and leaves that doc as it is.

No test was added or changed in code; the plan's test rows changed, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: card 7's contract test and stand-in sets against the new package definition — fixed (set `one` gains `libunwind8`, the test hubs' farm languages named).
- fix-consistency, MEDIUM: cards 2 and 11 live-hub rows with literal package lists — fixed (language with no `SystemPackages`, plus one card 2 row with `libunwind8`).
- fix-consistency, LOW: farm-language source undefined — fixed (cards 2 and 7 name the config's language row).
- fix-consistency, LOW: card 2's `checkPackages` doc stale — fixed.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set, MEDIUM: `Farm.SystemPackages` and `language.systemPackages` comments missing from card 6 — fixed.
- fix-affected-set, LOW: other tests asserting `apt-get install` — fixed as no change: `farm_test.go:975` is the `TestFarmLackingWarning` row and `pair_integration_linux_test.go:285,290` are in `TestFarmPair`, both named; `machine.provision` is on the card's list.
- fix-affected-set, LOW: `docs/rust-hub.md` and `docs/languages.md` stale — fixed (added to card 13).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- F29: the parent's decision "An offer carries the toolchain library packages too (F29, choice b)" asks that each hub's offered packages hold `gate.farm.packages` and the toolchain `SystemPackages`, filled by cards 2 and 7 and shown by card 11, so lacking lines name `lym peer start` alone.
  Carried out as listed under Changes.
  Not told to the parent: nothing was mistaken or redundant.
  Unverified: `farmToolPackages` (`git`, `tmux`) are not in an offer; card 6 relies on the peer setup script's own base packages covering them, as the review already stated.
