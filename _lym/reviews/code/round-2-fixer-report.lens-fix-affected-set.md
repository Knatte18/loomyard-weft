```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1 fix, covering every site that states which runs the batch wait waits for.

**Unchecked findings:** none. F1 is the only finding.

**LOW: twins of the added sentence "A run already at Finalize counts as arriving now" were left unchanged.**
- **Changed text:** the sentence was added to the `gatherBatch` comment in `finalize_gather.go`, to `doc.go`, `template.yaml` and `pattern/PATTERN-landing.md`.
- **Left unchanged:** these sites still describe the waited-for set only as other runs "estimated to reach Finalize within" that time:
  - `internal/landingshed/finalize.go:215`
  - `internal/landingshed/config.go:83`
  - `contracts/orchrole/role-landing-halts.md:7`
  - `contracts/recipes/jacquard-recipe.yaml:534`
  - `contracts/recipes/darn-recipe.yaml:306`
  - `contracts/recipes/hardener-recipe.yaml:177`
  - `contracts/recipes/sampler-recipe.yaml:262`
  - `docs/overview.md:1431`
- **Effect:** a reader could take these to exclude a run already at Finalize. None of them states that such a run is not waited for, so this is incompleteness rather than contradiction.

The same search found no remaining text saying that a run at Finalize is not waited for. That includes `_lym/landing/summary.md`, whose old bullet is replaced.

Tool calls:
1. One `git grep` over the repository (excluding tests and `docs/research`) plus a `grep` of `summary.md` for the wording behind F1's premise. My context had only a narrower search, taken before the edits and limited to some directories.
