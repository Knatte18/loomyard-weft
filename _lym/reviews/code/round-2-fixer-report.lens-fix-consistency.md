```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency self-check of the F1/F3 change set.

1. **MEDIUM**: `internal/gateslot/template.yaml`, the `gate.tiers.<tier>.diff_only` line. The new shared-type clause was inserted between the compile-break sentence and its parenthetical.
   - It now reads "…under the dotnet scoper a share that selects classes in more than one test project … keeps its tiers whole (a --diff call takes the computed scope's rule instead, under which those scopers run such a tier without shared_build whole)".
   - "Those scopers" and "such a tier" referred to the dotnet, python and typescript empty-share case. They now attach to the dotnet-only multi-project rule.
   - The clause belongs after the closing parenthesis.

2. **LOW**: `docs/overview.md`, the lines this branch added about the `finalize` key. F3's twin was left as it was.
   - They still say "as a tier's `diff_only` does" and "runs a `diff_only` tier whole". `PATTERN-config-key-names` covers docs as well as comments.
   - The same short form remains in `template.yaml`: "without shared_build" on the `diff_only` line, and the `diff_only tier` mentions on the gate-keys line and the risk comment that this branch added.

3. **LOW**: `_lym/landing/summary.md`, the sibling text of the edited Design decisions bullet.
   - "With this, the hub in question…" says a landing runs tier1 only over the classes its change reaches, and names only a project file or a high-risk path as running it whole. A change reaching two test projects now runs it whole too.
   - The `diff_only` bullet under "What changes" likewise names only unfollowable files as the .NET fallback.

Tool calls:
- `git diff ee92ee651 HEAD` over `docs/overview.md`, `cli.go`, the `gateslot` and `landingshed` files, added lines only: my context had not shown these sibling texts.

No throwaway repositories created.
