```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its siblings.

1. **BLOCKING**: `internal/areacli/geometry.go`, `resolvePathGrants` (F3) and its consumer `areaPathOf`.
   - **Problem:** a hub's `exec` path grant on a symlinked directory is now dropped from the area's `PATH`.
   - **Evidence:** `resolvePathGrants` now stores the resolved target in `PathGrant.Path`. `areaPathOf` appends that to `execRows`, and `AreaPath` compares it lexically (`within`) with the unresolved host `PATH` entries.
   - **Example:** a grant on `~/tools/current/bin`, where `current` is a link, with the same directory on the host `PATH`. It was kept before the fix and is cut now, although the area may execute there. If it was the only match, `PATH` becomes `/dev/null`.
   - **Contract:** this contradicts the new `docs/area-contract.md` bullet, "folders that lie within an execute grant or hold one".

2. **LOW**: the F8 rewording in `AreaPath` and `docs/area-contract.md` left its twins unchanged.
   - **Twins:** the `area.grants` comment in `internal/areaengine/template.yaml` and the `GrantKindPathFromExec` doc in `grants.go` both still say the `PATH` is built from the directories the area "may execute in".
   - **Mismatch:** directories that only hold an execute row are also kept.

No further tool calls were made, and no throwaway repository was created.
