```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 change (`Geometry.HubName`).

no findings

- **`DobbyGeometry`:** `HubPath` `/…/some-hub-LYMHUB` gives `HubName` `some-hub`. A path without the suffix gives its base name unchanged. The new calls cannot fail.
- **`alertTenterBudgets`:** `source.hub` is now `d.geom.HubName`. The non-test `dobbyengine.Geometry` value that carries data is built in `hubgeom`, and the other literals the grep showed in `beamcli` are empty error returns. A dobby therefore gets the name.
- **Tests:** the parent's red run shows that both the `hubgeom` assertion and the attribution assertions fail with their code broken.
- **Other consumers:** the search found no test that reflects over `Geometry` fields, so adding a field breaks none.

Tool calls:
- One grep over `*_test.go` for reflection over `dobbyengine.Geometry`: my context did not show whether any test enumerates its fields.
