```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that each set-premised finding's fix covered every member of its set.

Unchecked: none. I reran the search for each set-premised finding: F1, F2, F4, F5 and F6.

- **F1 (lym-only phrases in the recipe and harden stencils).** I grepped `contracts/stencils/harden/` (rubric and seed) for sandbox, tier-3, second-hub, across hubs, selfreport, `lym fabric` and `.dev-bin`. Nothing was left. The fixer's own repo-wide grep found nothing left for the recipe's phrases either.
- **F2 (tests pinning harden stencil prose).** I grepped `_test.go` files for "Hardener rubric", "## Substrate", "sandbox hub" and "lym selfreport". Every hit is unrelated to the hardener stencils: the fabric role guard, the hardencli sandbox build and a halt-test comment.
- **F4 (docs describing the hardener as lym-hub-only).** The remaining hits are the sandbox Hub runbook docs and research reports. `docs/overview.md:350` lists hardenshed's contents, and that package still holds the sandbox code, so the line stays true.
- **F5 (refusals routed by `harness`).** No other `refuseKey("harness")` or `Route("harness")` call exists.
- **F6 (hardenshed.Config literals with no Substrate).** The remaining literals are in `internal/loomcli`:
  - `hardenwiring_test.go:266` fails in `Entry()` before any seed.
  - `hardenwiring_test.go:287-288` exercise segment settings only.
  - `hardenwiring.go:407` falls back to the template, which sets lym-hub.

  None of them reaches `substrateBrief`. Its only production caller is `Campaign.SeedBrief`, wired at `internal/shedrecipe/entries_bouncer.go:383`.

no findings

I created no throwaway repository.

Tool calls:
1. Listed the harden stencils and grepped them for lym-only phrases. My context held only the rubric, not the seed stencil.
2. Grepped for hardenshed.Config literals repo-wide. My context held only the fixtures the review named.
3. Grepped docs and package files for sandbox-hub descriptions. My context held only the overview's hardener entry.
4. Read `hardenwiring.go`/`hardenwiring_test.go` around the Config literals and grepped for SeedBrief callers, to check whether those literals reach the panic.
5. Grepped tests for the dropped stencil strings and for harness-routed refusals. My context held only the files the review named.
