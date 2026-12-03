```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set.

1. **LOW**. Changed text: `_lym/landing/summary.md`, the new gate slots bullet under `## Design decisions`.
   - Summary: the new bullet admits the gate slots value may carry this machine's override, but two unchanged sentences in the same file still read as if no machine-specific value remains.
   - Evidence: the new text says "it is a slot count, which tells a reader nothing private about the machine, and the `As read on` line names whose override it may carry". The intro still says "so the table now holds nothing that describes one machine's setup". The parent bullet still says "only those that describe one machine's setup were dropped". The `GateSlots` doc in `internal/boardengine/beammodes.go` says "this machine's override included". The `As read on` bullet also says the table shows machine-layer values such as window placement. The accurate claim is that the table holds no private machine detail: no listener address and no account usage.

I found no other disagreement. The rewritten bullet in `docs/reference/claude-accounts.md` matches the warning conditions in `AccountOverview` (`accountverbs.go`). The `docs/overview.md` edit agrees with `internal/boardengine/doc.go`, `internal/hubgeom/doc.go` and the accounts block mention later in the overview. The `HubAccount.Name` doc change has no stale twin that my searches turned up. I created no throwaway repository.

Tool calls:
- grep over `internal`, `docs` and `README.md` for README, accounts block and hub settings table claims: my context held only some of those sites.
- grep over the account docs and sources for README, warning row and account row wording: the first search matched single lines only and did not cover these terms.
