```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of those wrong.

**Per change: what I found and whether it is covered**

1. **New `internal/tenting/agentpolicy/grants.yaml`**, a shipped template whose sections are required, placeholders, grants, read_only, env and network.
   - `docs/overview.md`: covered by the diff's two added lines.
   - `tenting` package doc (`internal/tenting/tenting.go`): covered by the added paragraph.
   - `docs/tenter-network.md` tells the operator how to build a hub's `_tenter/grants.yaml`. It is **not covered** (finding F1).
   - `docs/area-contract.md:66` names `_tenter/` as the agents' policy and says nothing about who writes it. Still true; covered.
   - `DeclaredPlaceholders` (`tenting.go:520`) reads the operator's `_tenter/` at runtime, never the template. Unaffected.
   - Fixtures that write their own grants files (`internal/shuttleengine/tenter_test.go:84,779`, `internal/claudecli/machine_test.go:43`) are independent of the template. Unaffected.
2. **New test `internal/tenting/agentpolicy_test.go`.**
   - PATTERN-test-speed: one `tiergate.Require(t, 1)` per test and a subprocess in tier1. Covered.
   - PATTERN-child-processes: the `go list` start is logged through `logger` and waited on by `Output`. Covered.
   - PATTERN-test-only-code: the helpers live in a `_test.go` file. Covered.
   - PATTERN-sole-parsers: its entry for grants is "The placeholders a tenter grants file declares: `internal/tenting`, through `DeclaredPlaceholders`; every other check of the file is tenter's own." The test parses with tenter's own `ParsePolicy` and compares tenter's model, so lym adds no parser. Covered.
   - PATTERN-code-conventions: the test spells the file name `grants.yaml` again although `tenting.go:71` already holds it as `grantsFileName`. Finding F2.
3. **Package doc paragraph in `tenting.go`.**
   - It names no other symbol, and no code reads it. Covered.
4. **`docs/overview.md` lines 772–773.**
   - They agree with the template and the test. Covered.
5. **Commit message (44aea98).**
   - It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Covered.
   - The directive declares no PATTERN changes, so there is nothing to land. The diff touches no stencil.

**Findings**

- **F1 — MEDIUM, consistency, `docs/tenter-network.md:4-5`.**
  - The page still says "Copy the block below into the hub's `_tenter/grants.yaml`, beside the filesystem grants you write yourself."
  - The repository now ships a whole agent policy (`internal/tenting/agentpolicy/grants.yaml:306-327`) that an operator copies into `_tenter/`. That policy has its own `env` and `network` sections, port 3128 and Anthropic-only routes.
  - The page's block also has top-level `env:` and `network:` keys (`docs/tenter-network.md:18-30`), plus GitHub routes and `LYM_GITHUB_API_URL`. Copied beside the template, the file would hold the same top-level key twice.
  - The diff leaves the page saying the operator writes the filesystem grants, and never says how the block relates to the shipped template: merge into its `env`/`network` sections, or replace them.
  - Evidence: `docs/tenter-network.md:4-5,18-30`; `internal/tenting/agentpolicy/grants.yaml:293-327`; the diff's added line at `docs/overview.md:772`.
- **F2 — LOW, consistency, `internal/tenting/agentpolicy_test.go:23`.**
  - `agentPolicyPath = "agentpolicy/grants.yaml"` spells the grants file name again, though the package already holds it as one named constant, `grantsFileName` (`internal/tenting/tenting.go:71`).
  - PATTERN-code-conventions says "a name or path that can go stale is one named constant".
  - The fix is to expose it through `export_test.go`, which already exists for this kind of exposure, and build the path from it.
  - Evidence: `internal/tenting/tenting.go:71`; `internal/tenting/export_test.go`; the diff's `agentpolicy_test.go:23`.

**Tool calls**

1. Grep for `lym-agent`, `_tenter/grants` and `grants.yaml` across the repository, plus the grants lines in `PATTERN-sole-parsers.md`: the affected set outside the diff was not in my context.
2. Read `PATTERN-sole-parsers.md` 1-45, the definition of `DeclaredPlaceholders`, and the matching lines in the docs and fixtures: I needed the sole-parser entry's exact wording and the `_tenter/` references.
3. Grep for the `grantsFileName` definition, `export_test.go`, the template's section lines, and `docs/tenter-network.md` 1-30 and 100-125: the network doc and the constant were not in my context.
4. Read `agentpolicy/grants.yaml` 290-327: the template's `env`/`network` sections, to compare against the network doc's block.

I created no throwaway repositories.
