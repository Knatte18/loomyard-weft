```yaml
lens: fix-affected-set
outcome: reported
```

no findings

The sets were checked as follows:

- **F4:** `hostGeometryOf` has three callers.
  - `RestrictionToMeasure` is fixed.
  - `hostGeometry` already names the account directory.
  - `describeArea` in `internal/areacli/show.go` makes no no-write claim.
  - "writes nothing" appears once in `internal/areacli`, at `measure.go:32`.
- **F5:** only `internal/areacli/doc.go` lists the exempt verbs, and it now names the shortcut exemption. `README.md:99` already describes `lym s` over an area hub.
- **F6:** the `AreaDirOverridesTheHostValue` subtest at `internal/areaengine/env_test.go:51` also uses the shared `roots`. Its assertions test only `LYM_AREA_DIR`, so the added `SSHAgentSocket` does not affect it.

Throwaway repositories created: none.

Calls made:
1. Grep for `hostGeometryOf` callers, "writes nothing" and the exempt-list docs. My context lacked the caller set.
2. Read `geometry.go:200-216` and grepped `show.go` and the docs. My context lacked `hostGeometry`'s doc and the docs' exemption wording.
3. Read `show.go:118-134` and grepped `README.md`, `docs/area-contract.md` and the `roots` uses. My context lacked `describeArea` and the other `roots` users.
