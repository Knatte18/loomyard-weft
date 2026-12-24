```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decision record's goal points (code-scope lens). The record holds no `Added after Discussion` entries and there is no plan.

**Per change**

| Change | Traces to |
| --- | --- |
| `internal/runprofile/template.yaml`: `solid` darn and sampler to 2/3, `wide` darn and sampler to 3/4 | G1, the value table |
| `internal/runprofile/template.yaml` header: the one-round line is replaced by two lines on where rounds climb and where they stay at one | G2 |
| `internal/runprofile/doc.go`: the one-round sentence is replaced by two sentences | G2 |
| `internal/runprofile/runprofile_test.go`: `darnCode` 2 and 3 for `solid` and `wide` | Forced by G1; `9f3c9b021` changed the same rows |
| `internal/configcli/configcli_integration_test.go`: `solidDarn` literal, 4 -> 3, template 2, and the stale "reads as light's" comment removed | G4 |
| `internal/hubreconcile/ensure_integration_test.go`: the same, plus `solidDarnFollowed` | G4 |
| `internal/loomcli/wiringfamily_pairbudget_test.go`: wide budget 3 and 4 in expectations and comments | G4; the named `riskbudget_integration_test.go` was deleted in `2e40ce8b3`, which moved its content here |
| Same file: review files for rounds 1 to 4 and an escalation at round 4 | Forced by G1; the circling refusal needs a latest round at or past the new hard cap of 4 |
| Same file: the reworded comment on the layered budget of 2 and 3 | Forced by G1; `solid` now holds 2 and 3, so "which no profile holds" became false |

**Per decision**

- **G1, climb the darn and sampler values:** built by the template values. All four profiles match the table; `speed` and `light` already held it.
- **G2, change the header and `doc.go`:** built by both prose hunks.
- **G3, find and correct other text stating the cap:** no change beyond G2 and the test comments, and none needed. The searches in context found no other live statement outside `docs/research`. The Bolt checkout's `profiles.template-base` is written by the reconcile.
- **G4, bring the tests along:** built by the three test files above.
- **G5, `arras`, `tapestry`, `docs`, `research`, `driver` and `docs/research` stay:** held; the diff touches none of them.
- **G6, add nothing for a hub's own `profiles.yaml`:** held; there is no reconcile or migration code.
- **Done when, `lym board profiles` shows the table:** built by G1 for a hub that takes the template. This hub's output still shows 1/2 for `solid` and `wide`, as the record expects until the reconcile after an upgrade.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built or held.

**Tool calls:** none. **Throwaway repositories:** none.
