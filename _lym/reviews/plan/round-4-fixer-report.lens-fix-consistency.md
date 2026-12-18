```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens on the round-4 change set in cards 2, 6, 7, 9, 11 and 12.

**[MEDIUM] Card 7 test row and stand-in sets contradict the new package definition**
- Changed text: `07-hub-facts-reader.md` Test paragraph, "with the hub's farm language one whose row has `SystemPackages`, so the set's packages hold those too".
- Summary: the same card's stand-in sets are still literal. `one` is "the packages `git` and `libssl-dev`" and `two` has a hub "with no package".
- Evidence:
  - A hub whose farm language has `SystemPackages` makes the reader return `gate.farm.packages` plus those libraries.
  - The set `one` and the set `two`'s package-less hub therefore cannot equal the reader's output by `cmp.Diff`, unless the sets list the libraries or the test hub's language row has none.
  - The card names neither, and `HubFactSets` stays language-independent.
  - The test line itself says the set's packages hold the `SystemPackages`, which the unchanged `one` literal does not.

**[MEDIUM] Cards 2 and 11 assert the old literal package lists through `liveHubs`**
- Changed text: card 2's `linkedHub.Packages` and `liveHubs` (now through `Languages.FarmOf`).
- Unchanged siblings:
  - `02-offer-public-data.md:78` — "a harness whose live hub names the peer and the packages `git` and `libssl-dev` reads back ... with that hub".
  - `11-approve-by-pairing-code.md:67` — "records those packages with the hub".
- Summary: with a farm language that has `SystemPackages`, the token's packages are `git`, `libssl-dev` plus the libraries. Card 2 line 73's `BuildOffer` and `ReadOffer` row is unaffected, since it hand-builds the `Offer`. Both live-hub rows need either a farm language with no `SystemPackages` or an expected list that includes them.
- Evidence: the grep hits at those lines.

**[LOW] Card 7's language lookup is undefined for `peercli`'s `liveHubs`**
- Changed text: card 7 "the hub's farm language" and card 2 "as `farmSetupPackages` reads them".
- Summary: `farmSetupPackages` takes the hub's farm language from `farmLanguage(cfg)`, which is unexported in `internal/gatecli`, so neither card says where `peercli` or `cmd/lym` gets it. Neither card's Uses lists a farm-language reader or `Languages.FarmOf`.
- Evidence: `internal/gatecli/farmssh.go:173`, shown by the parent's earlier read.

**[LOW] Card 2 `checkPackages` doc is stale**
- Changed text: `02-offer-public-data.md:47`.
- Summary: it still says the hub's "farm packages on this machine hold a name that is no Debian package name" and tells the operator to correct the hub's config. A bad name can now come from a language row's `SystemPackages`, which the operator cannot correct in their hub's config.
- Evidence: the new `OfferHub.Packages` definition at `02-offer-public-data.md:43`.

I found no disagreement in the rest of the change set. The card 9 test ref and `InWSL` text agree with card 12's `discoversHere`. Card 12's `Uses` and Intent agree. Card 6's `farmInstallCommand` additions agree across Edit, Intent and the grep list.

I created no throwaway repositories.

Tool calls:
1. `grep` over `_lym/plan/*.md` for `gate.farm.packages`, `libssl-dev` and `farm.packages`, to find twins of the changed package text in cards my context did not show (card 5 and others).
