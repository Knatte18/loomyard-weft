```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set's agreement with its siblings (fix-consistency lens).

**LOW: the lym-hub fixer no longer gets the suite file's path**
- Changed text: `contracts/recipes/hardener-recipe.yaml`, Harden-Burler-Fix instructions. The fix replaced "When `tools/sandbox/` holds a `SANDBOX-&lt;MODULE&gt;-SUITE.md` for the module, … keep the sandbox coverage test green" with "When the repository keeps a suite file for the module, … keep its coverage check green".
- Summary: lym's own campaigns lost the pointer to where their suite files live. `lymHubBrief` in `internal/hardenshed/substrate.go` did not take up the lym-specific form, though the review's F1 offered that as the alternative.
- Evidence: `tools/sandbox/` holds `SANDBOX-BURLER-SUITE.md`, `SANDBOX-CORE-SUITE.md`, `SANDBOX-FABRIC-SUITE.md` and others. The `lymHubBrief` text at `substrate.go:22-30` names no suite file or coverage test, so a lym-hub fixer now has to find them itself.

**Siblings checked, no finding**
- The `substrateBrief` panic text "which LoadConfig refuses" now holds, because LoadConfig refuses the null value.
- `CheckValues` still documents the refusal it makes.
- The `TestCampaignSeedBrief` field comment "wantSubs and wantAbsent" still fits the live-tier row.
- No test or code still expects `ROUTE(harness)` or `refuseKey("harness"`.
- The remaining "sandbox hub" text sits in code that only the lym-hub substrate uses: `reap.go`, `sandbox.go`, `doc.go:31` and `lymHubBrief`.
- The harden stencils hold no more "tier-3", "second-hub" or "across hubs".

Tool calls:
1. Grepped `internal/hardenshed` and the harden and bouncer stencils for leftover lym-only phrases, and `internal/` for routing by `harness`. My context lacked the package doc and those stencils.
2. Listed `tools/sandbox` and grepped for references to the suite files, to see whether the rewording dropped a real pointer. My context lacked the repository's suite-file layout.

No throwaway repository was created.
