```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind F1 and F2 and check the fix covers every member.

**Findings:** none.

**Checked, no gap:**
- **F2 (module names and key paths):** no `"loom"`/`"drift"` literals or request-key path literals remain in `internal/orchcli`. Every non-test use of `loomModule` and `configModule` in `loomengine` and `driftengine` now goes through the exported constants.
- **F2, left as they were:** these were already in place and are not new copies the diff added.
  - `internal/loomengine/config.go:704,706` and `internal/loomengine/motif.go:115`: key-category map entries.
  - `internal/driftengine/config.go:157,208`: a yaml tag and a category map entry.
  - `internal/runprofile/reinterpret.go:43`: `loomModule = "loom"`, a separate declaration in another package. The review did not name it.
- **F1 (config key logged as split attributes):** the only orchcli site, `internal/orchcli/rolerequests.go:62`, now logs `configengine.KeyName(...)`. The one other `"key"` log in these packages, `internal/orchengine/config.go:139`, logs a bare path next to a `keyName(...)` message, and the review did not name it.

**Not checked:** F3, F4, F5, F7, F8 and F9 are not set-premise findings. The rest of the self-check, including the byte-aim decision F6, is left to the other lenses and the parent.

**Tool calls:**
1. One grep across `internal` for the F2 literals and `loomModule`/`configModule`, to confirm no copy is left (my context only held the pre-edit grep).
2. One grep of `internal/orchcli` and `internal/orchengine` for split `"module"`/`"key"` log attributes (F1), to confirm no other site logs that way.

No throwaway repository created.
