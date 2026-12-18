# loomcli: shared hub templates, fewer hub flows, wiring rules to loomcore

`internal/loomcli`'s tests spent most of their git calls building one hub template per test family
and proving, over real hubs, rules that can be tested without one.
This change shares the templates, cuts the hub flows to what needs a real repository,
and moves the rules the wiring decided between its reads into `internal/loomcore`.
Loom's behaviour is meant to be unchanged.

## What changes

- **Hub templates.** The tests register one template per hub shape and copy it through one helper, `copyHubTemplate`.
  The helper ends the processes a copy's verbs leave behind, such as a detached pusher or board sync,
  before the copy is removed.
  That cleanup now waits on a ticker instead of `time.Sleep`.
- **Landing queue.** Four flows remain: a run that lands alone, a batch, a failed batch that bisects,
  and an index row over real parents.
- **Parent push and local landing.** Parent push keeps the held landings that settle with their done writes
  and a beam member's push through the beam's target.
  Local landing keeps its real-merge and real-origin steps.
- **New unit tests** in `internal/landingshed` and `internal/runpusher` hold the rules of the dropped cases.
  No production code changes in either package.
- **Wiring rules.** Commit pathspecs, run commit subjects and notices, the landing re-check's wording, landing reads
  and the Ahead-Check's dependency and plan reads move from `wiring.go`, `landingdeps.go`, `aheadwiring.go`
  and `pawlwiring.go` into new `internal/loomcore` files with unit tests.
  The wiring still does every read.
  The file-length entry of `wiring.go` drops from 1651 to 1611, and that of `landingdeps.go` from 1177 to 1160.
- **Reads and wiring tests** keep one step per seam kind, entered through a `lym loom` verb, an exported function,
  a deps constructor or a `loomCLI` wiring member.
- The test-speed study under `docs/research/speed/` records the outcome.

## Figures

Git calls of `internal/loomcli`'s integration tests, for the whole package and for each test family run alone:

| Run | Before | After |
|---|---|---|
| Whole package | 15,788 | 8,880 |
| Landing queue and index row | 5,296 | 2,461 |
| Parent push | 3,636 (older base) | 1,311 |
| Local landing | 1,768 (older base) | 1,084 |
| Reads | 2,228 (older base) | 847 |
| Wiring | 1,558 (older base) | 626 |

The figures marked "older base" were measured on 2026-12-17, on an earlier commit than the one this change starts from.

## Design decisions

- Some assertions are gone because they needed values injected below the wiring:
  the slug text `pairSlugOf` returns, the commit that stays local inside a tent (held by a `loomcore` test),
  and two owner-verdict rows that now read this machine's own identity.
- The goto guards, `aheadCheckGotoGuard` among them, stay in `internal/loomcli`,
  as does its read `codeBranchHoldsOwnCommit`.
- No git read moves in process.

## To check by hand

- The queue tests keep two subtests beyond the four flows, `AFailedEntryRemovalKeepsDone`
  in `internal/loomcli/finalize_queue_integration_test.go`
  and `ACulpritLeaderLandsNothingAndGoesToItsFixer` in `internal/loomcli/finalize_queue_bisect_test.go`.
  No `internal/landingshed` table row can drive either case through the wired seams.
- The tree-scope assertion in `wiringHardenerRecipe` (`internal/loomcli/wiringfamily_pairbudget_test.go`)
  covers the hardener recipe taking its trees from `hardener.yaml` rather than `darn.yaml`,
  a choice no `internal/loomcore` rule holds.

## Merge danger

**Door:** two-way
**Blast radius:** loom
