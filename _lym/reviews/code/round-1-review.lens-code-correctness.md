```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches the diff adds or changes.

| Function or branch | Case run | Result |
|---|---|---|
| `ReinterpretArrasDefault` | Passes `shedrun.RecipeArras` = `"arras"` (`internal/shedrun/seed.go:92`) to the shared rewrite. Same key and same messages as at the base. | correct |
| `ReinterpretPawlDefault` | Passes `shedrun.RecipePawl` = `"pawl"` (`internal/shedrun/seed.go:77`). | correct |
| `dropUncoveredDefault`, YAML that does not parse (`defaults: [`) | Unmarshal fails and the error is returned wrapped as "parse the profiles config". | correct |
| `dropUncoveredDefault`, empty file | `document.Kind` is not `DocumentNode`, so the bytes come back unchanged with no line. | correct |
| `dropUncoveredDefault`, root is a scalar | Decode into a map fails and the error is returned as "decode the profiles config". Same as at the base. | correct |
| `dropUncoveredDefault`, no `defaults` entry | `defaults` is a nil map, so `named` is false and the bytes come back unchanged. | correct |
| `dropUncoveredDefault`, `defaults.pawl: 3` or `null` | Not a string, so the bytes come back unchanged. The load's own check refuses such a file. The rewrite was never meant to fix that. | correct |
| `dropUncoveredDefault`, `defaults.pawl: light`, `light` still holds a pawl block | `covered` is true, so the bytes come back unchanged. | correct |
| `dropUncoveredDefault`, `defaults.pawl: light`, `light` has no pawl block, own key | The key is removed and the document re-encoded. It returns one flagged line opening `defaults.pawl: light is dropped`, which the configsync rows assert. | correct |
| `dropUncoveredDefault`, `defaults.pawl` names a missing profile `ghost` | `profile` is nil, so not covered, and the default is dropped. The file then loads. Same as the arras behaviour at the base. | correct |
| `dropUncoveredDefault`, `defaults: *anchor` (an alias) | `mappingValue` returns the alias node. `holdsBesideOwnKey` decodes the alias and still finds pawl, so it returns one flagged hand-edit line and the bytes unchanged. | correct |
| `dropUncoveredDefault`, pawl default supplied only through a merge key | `removeMappingKey` returns false, giving the flagged hand-edit line and unchanged bytes. | correct |
| `dropUncoveredDefault`, encode fails | The error is returned and no partial bytes are written. | correct |
| Order of the arras and then pawl rewrites, followed by the jacquard carry, on a file that needs both drops | Each rewrite re-parses the bytes the previous one returned and touches only its own key. The jacquard carry reads only the tapestry and jacquard keys. | correct |
| `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop`, how the pawl hub file is built | The pawl block is put after the raddle block in each profile, and the pawl default is set to `solid` and then repointed to `light`. If the edited row's `Replace` misses, the default is dropped and the `wantDefault: light` assertion fails, so a miss cannot pass quietly. | correct |
| `TestTemplateLadder`, the pawl checks | `Default(pawl)` must be `""`, and `Settings(profile, pawl)` must refuse for each starting profile. Either check fails if the template still holds the pawl default or blocks. | correct |

Findings: none.

Tool calls:
- Grepped `internal/shedrun/*.go` for the `RecipePawl` and `RecipeArras` values. My context held their uses but not the values the wrappers pass.
