---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Took the review's second option: card 6's Intent states that serveopen.go's header names `lym board open` alone, instead of adding the file to the Edit list."
  - id: F2
    disposition: ruling
    reason: "The parent recorded the Added after Discussion entry that licenses internal/hubboard; cards 2, 3 and 6 stand as written, so no plan change."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, plan round 1

## Changes

- **F1** (card 6, **The verb**): states that `serveopen.go`'s header comment names `lym board open` alone, since the `removedVerbs` scan reads every production `.go` file.
  The review offered the Edit-list option only if the gate admits a file glyph beside member glyphs; I took the Intent sentence it names as the other option.
- **F3** (card 2): dropped the **Delete:** group and the five function Create glyphs; added a **Move:** group with `internal/boardcli/layoutseams.go` and `internal/boardcli/foreignhub.go`.
  `Config` and `internal/hubboard/doc.go` stay under **Create:**.
- **F4** (cards 10 and 11): card 10 says that a live slug with no branch, usage directory or run record adds no session and no finding, and stays a live run at zero known cost.
  Card 11 says such a run's `RunCost` has no `Rows`, `KnownUSD` 0 and `CostUSD` nil.
- **F5** (card 11): a slug of `CostOptions.Live` with an archive tag in the window is left out of `Live`; `Live` is now defined as those without a tag.
  `TestComputeCostPerRun` gains a live slug equal to the second landed run's.
  Card 12 says that such a landing run shows no bar in `cost-live`.
- **F6** (card 5): `refuseLayout` takes the server's dev directory, names the dev directory's layouts file in dev mode and `lym config view` from the prime otherwise.
  Its two callers, `Server.serveLayout` and `Server.serveStylesheet`, join the Edit list.
- **F7** (card 12): each `cost-live` bar is SVG drawn in Go with a `<title>` holding the run and its known cost; `TestCostPanels`' live row checks the bar titles.
- **F8** (card 6): `refuseBoardVerb`'s nil-location text names why the refusal stands: `lym board open` opens the hub of a worktree, which `--board-path` does not resolve.
  The refusal stays.

No test was added or changed in code, so no red-check applies.
`lym loom validate-plan` on the plan directory reports no blocking finding.

## Self-check

- fix-claims: no findings.
- fix-consistency, LOW: card 5's new `refuseLayout` parameter leaves its two callers off the Edit list; fixed, both added.
- fix-consistency, LOW: card 11's `Live` definition disagreed with the tag exclusion, and a live run with no record had `CostUSD` unstated; fixed, both stated.
- fix-consistency, LOW: card 11's test sentence did not say which run the live slug repeats; fixed, the second landed run's.
- fix-proposal, LOW: same `refuseLayout` callers gap as fix-consistency; merged, fixed.
- fix-proposal, LOW: card 12 was silent on a tagged landing run in `cost-live`; fixed, card 12 says it shows no bar.
- fix-proposal, LOW: nil versus zero `CostUSD` for a live run with no record; merged with the consistency finding, fixed.
- fix-affected-set, LOW: same `refuseLayout` callers gap; merged, fixed.

All four forks returned reports.

## Disputed

None.

## Deferred

None.

## Rulings

- **F2**: the parent's decision (Added after Discussion entry "internal/hubboard holds a hub's board-config wiring") licenses `internal/hubboard` and says cards 2, 3 and 6 stand as written.
  No plan change was needed; I told no one.
