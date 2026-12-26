---
verdict: APPROVED
findings:
  - id: F13
    carries: F5
    severity: MEDIUM
    class: design
    location: internal/gatecli/scope.go#narrowDiffOnlyTiers
    summary: "The arbiter's ruling on landing is not in the code: on a gate key of scope all, diff_only, low_paths and --tier0-base still narrow tiers of every hub language, and the narrowed tiers still skip another language's source."
    fix: "Build what the ruling asks: \"on a gate key of scope all, gate.tiers.<tier>.diff_only, gate.risk.low_paths and --tier0-base narrow only tiers of the row gate.scoper names, and every tier of another row runs whole; there a changed source file of another hub language that the row cannot place makes the narrowed tiers run whole instead of being skipped, while a file the row can place, such as one under a Go package directory, still narrows as before, and inert files and input_paths keep their current handling\". (1) In internal/gatecli/scope.go drop the loop over cfg.HubLanguages() in narrowDiffOnlyTiers and narrow once with cfg itself, so narrowOwnDiffOnlyTiers folds into it; hubKeptTiers(cfg, request) then leaves out the tiers of other rows. (2) In tier0BaseScope delete the line that replaces cfg by its ViewOf tier0's language, so gatecore.Tier0BaseApplies judges the hub's own row. (3) Add beside pathRules in internal/gatecli/tierlanguage.go a function that returns impactset.PathRules{Inert: cfg.Inert} with no Foreign, for a key of scope all. In both functions of scope.go pass it to impactset.DeriveTargets, and replace nothingCountsSince with outsideGoModules by allInertSince(ctx, cfg, root, base). (4) The python, typescript, dotnet and rust derivations take their rules inside kind.diffShare (dotnetDiffShare, importDiffShare, rustDiffShare), which the computed form shares. Give the diffShare field in internal/gatecli/scopekind.go and those three functions a parameter of type impactset.PathRules: narrowTiersByDir passes the new rules, and the callers behind diffScopeByDir pass pathRules(cfg), so the computed, --base and --card forms stay as they are. The python, typescript and dotnet functions hand on rules.Skips, and rust the rules themselves. (5) Correct the comments of the changed functions, the --tier0-base text at internal/gatecli/doc.go:46 to :48 (it holds when gate.scoper is go and tier0 is of that row), docs/languages.md:48 to :49, docs/rust-hub.md:44 to :45, and in internal/gateslot/template.yaml the diff_only comment and the low_paths sentence \"On the finalize key, a low-risk change runs every tier as gate.tiers.<tier>.diff_only does\", so each says that only tiers of gate.scoper's row narrow and that an unplaced source file of another language runs them whole. (6) Add a case beside the step \"a diff_only tier of a key of scope all runs over the diff from the merge base\" in internal/gatecli/scopes_integration_test.go: a go hub, tier0 go and tier1 with scoper dotnet and command {targets} {filter}, no covers, both diff_only, and finalize over [0, 1] with scope all. An edit of cs/Lib/Circle.cs wants ./... for both tiers, and an edit of lib/lib.go alone wants tier0 over ./lib ./user and tier1 over ./.... Name no language in the choosing code. Unverified: which guard invocations follow the narrowed tier0 in that case, and that the new case fails on today's code, since this review ran no edited tree."
prior:
  - id: F1
    status: resolved
    answer: cardSeeds returns the seeds unfiltered for a row with no source extension, deriveWholeScope then runs whole on the empty File, and checkSymbolCardKeepsTiersWhole covers every such row.
  - id: F2
    status: resolved
    answer: withCardInputTiers matches every regular file of a symbol's directory, and widens a tier of another row than the plan's when a target's files are unknown. The mixed flow covers a Go symbol.
  - id: F3
    status: resolved
    answer: seedOfOtherLanguage sets Language only for a glyph that is not a self glyph, and the Makefile# row pins it.
  - id: F4
    status: resolved
    answer: checkTiersTogether compares Config.TestedLanguage, so a go-json tier under an unnamed pytest tier is refused, while two unnamed pytest tiers of a go hub both read as python and load.
  - id: F5
    status: open
    answer: The ruling's premise holds, since the merge base narrowed only the hub's own row and passed over no other language's source at landing, but no commit of the range builds the ruling. Carried as F13.
  - id: F6
    status: resolved
    answer: The default case of checkChangePerLanguage fails when a tier's own file gives an empty share without noTests, and the rows come from the shipped table.
  - id: F7
    status: resolved
    answer: Commit 8a959727e carries both Loosened-Check trailers, each with what the check gave on this branch.
  - id: F8
    status: resolved
    answer: PATTERN-language-table now states the ExtrasView and TakesGoExtras case.
  - id: F9
    status: resolved
    answer: docs/languages.md, the computeScope comment and the package doc state what a go tier runs under --card.
  - id: F10
    status: resolved
    answer: The three refusals ask for a tier of the go row and offer gate.tiers.<tier>.scoper, and the pinned texts follow.
  - id: F11
    status: resolved
    answer: The listed places now speak of the hub's languages or of Go tiers.
  - id: F12
    status: resolved
    answer: Commit 8a959727e carries a Root-Cause trailer that names the unread counter.
---

One prior finding stays open, F5, now ruled on and carried as F13.
The other eleven are resolved, and I found no new blocking defect on the changed hunks.
`lym gate test` over the tier0 tests of `gatecli`, `gateslot`, `planparser`, `langtable`, `impactset` and `rustimpact` passed: 2681 passed, 46 skipped, none failed.
I did not run the tier1 flows in this round; what I say of them comes from reading them.

### [MEDIUM] Landing still narrows every language's tiers

**Location:** internal/gatecli/scope.go#narrowDiffOnlyTiers

**Issue:** The arbiter ruled that landing stays as it was before this change.
The code still does the opposite in three places:

- `narrowDiffOnlyTiers` calls `narrowOwnDiffOnlyTiers` once per name of `cfg.HubLanguages()`, so a `diff_only` tier of another row, and every such tier on a low-risk change, narrows at landing.
- `tier0BaseScope` replaces `cfg` with the view of tier0's language, so `--tier0-base` narrows a Go tier0 in a hub whose `gate.scoper` names another row.
- Both hand `pathRules(cfg)`, with its `Foreign` rule, to the derivation, and `narrowTiersByDir` reaches the same rule through `kind.diffShare`. In a Go hub, a landing that changes only `cs/Lib/Circle.cs` therefore runs nothing of a `diff_only` Go tier.

At the merge base the same functions read the hub's own row alone and passed no rule for another language's source, so such a file ran the tiers whole.
The ruling's premise is therefore true.
`docs/languages.md`, `docs/rust-hub.md`, the package doc and the template do not state the ruled behaviour either, and no flow case covers a landing key in a hub of two languages.

## Focus verdicts

- **Card form, every row:** not a defect. A file seed is judged by the row's own rules, a member symbol of another hub language is dropped only for a row that lists source extensions, and a self glyph or a directory runs the tiers whole. The go row's different rule under `--card` is documented.
- **Declared inputs under `--card`:** not a defect. A symbol, an unreadable directory and an unknown file all widen the tiers of other rows. A tier of the plan's own row is left to its own derivation when the file is unknown, as `docs/languages.md` says. The flow case fails if the symbol case stops working; no case covers an unreadable directory.
- **`covers`:** no new blocking defect. Under `gate.scoper: none`, two tiers that name no scoper may still join a `go-json` and a `pytest` counter, since that row's tests may be of any language. The merge base accepted that config too.
- **Test over every row:** not a defect; see F6.
- **Landing:** open; see F13.
- **Trailers:** present; see F7 and F12.
