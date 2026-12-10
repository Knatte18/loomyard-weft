```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

1. **`code-tests` leaves the `review-code` fans** (`internal/lenses/template.yaml`, `internal/lenses/sets/csharp.yaml`). Every member is covered:
   - The fan count and order assertions are updated to 3 and the three-lens order (`internal/lenses/config_test.go:374`, `:392`).
   - The lens definition is kept (`template.yaml:310`), so the `fan names undefined lens` check passes and the 39-lens count holds.
   - `code-tests` is no longer added to `procedureLenses` by any fan, so `emphasisLineGaps` would flag it, since its prose ends in "Your list:" with no emphasis line. The test adds an explicit exemption with a comment (`config_test.go:418-419`).
   - `writerFanGaps` does not read `procedureLenses` (`config_test.go:67-79`). The exemption therefore does not weaken the check that a writer runs every procedure.
   - The prose assertions on the `code-tests` lens text (`config_test.go:442`, `:460`) still hold, because the lens still exists.
   - The `remove: [... code-tests ...]` subtest (`config_test.go:722`) still empties `review-code`, since the three remaining lenses are in its remove list.
   - The `docs/dotnet-hub.md` example fan is updated, and its prose at `:232` and `:250` still reads true.
   - `docs/overview.md:1974` names the fan, not its members, so it needs no change.
   - The other language layers (go, python, typescript) do not override `review-code`.
   - No stencil, spec or contract names `code-tests` (grep of `contracts/` and `internal/` `*.md`/`*.tmpl`/`*.yaml`).
   - `lensreport_test.go` uses `code-tests` only as an example lens name for paths and parsing, which this change does not affect.
   - The `docs/research/` mentions are measurement reports, which are exempt.
   - On hub reconcile, a hub `review-code` list that differs from the template is kept as written (`internal/lenses/doc.go:9-11`). The change description's design decisions state this ("A hub that tuned either keeps its own value"), and the docs example now shows the new list.

2. **Code-Review is 1 round, hard cap 2, in solid and wide darn/sampler** (`internal/runprofile/template.yaml:74,76,91,93`). Every member is covered:
   - `TestTemplateLadder` rows for solid and wide are updated, and sampler is pinned to darn's rounds.
   - The reconcile fixtures in `internal/configcli/configcli_integration_test.go:441-447` and `internal/hubreconcile/ensure_integration_test.go:463-469` are updated. `solidDarn = lightDarn` hits solid's block on the second replace, because light's block was turned solo first and speed's darn has 0/1. That holds in both files, and the expected `4 -> 2` and `template 1` follow from base 3/4, file 5/4 and template 1/2.
   - The risk-budget tests in `internal/loomcli/riskbudget_integration_test.go:23,72,134,181-186` are updated. The high (1/2), low (0/1) and layered (2/3) budgets stay distinct.
   - `internal/configsync/testdata/profiles-flat.yaml` keeps 2/3 and 3/4. That file is an old-format migration fixture, not the template, so it is correctly left alone.
   - `loomengine`'s default `code.max_bounces: 1` already matches.
   - Tapestry, arras, docs, research and driver already ran 1 round.
   - The comments in the template header (`template.yaml:9-10`) and in `runprofile/doc.go:26-27` are updated. They state that the hard cap is rounds plus one, which still holds.
   - No doc, stencil or contract states solid's or wide's Code rounds (grep of `docs/*.md` and `contracts/`).

3. **The study is marked acted on** (`docs/research/arras-code-perch-yield.md` preamble, `docs/research/README.md:61`). This is covered:
   - The status is `acted-on`, which is one of the allowed values.
   - The outcome does not open with a status word, as `README.md:27,36-37` requires for an acted-on study.
   - The cited commits `492ad0530` and `324ef1cda` match the range's `git log`.
   - The preamble and the index entry change in the same diff, as PATTERN-research-preamble requires.

4. **Commit messages and departures:** the range has no `Pattern-Departure:` trailer. No trailer is needed, because no change departs from the answer key's way. No PATTERN changes are declared, so there is nothing that had to land.

**Findings:** none.

**Tool calls:**
1. Grep of `contracts/` and `internal/` md/tmpl/yaml for `code-tests`, and of docs and contracts for Code-Review round counts per profile and for fan-size wording. My context had covered only `.go`, `docs/` and the lens yaml files.
2. Read of `internal/lenses/doc.go` and the `template.yaml` header for how hub reconcile treats a hub `review-code` override. My context lacked the lens reconcile rule.

I created no throwaway repositories.
