```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness lens).

**LOW: the first tented Codex launch on a machine still cannot write the agent caches**
- Changed text: `internal/shuttleengine/codexengine/template.yaml:7`, `writable_roots` now lists `~/.cache/lym-agent/go-build` and `go-mod` (F1).
- Concrete input: tenting is on, `~/.cache/lym-agent` does not exist yet, and a Codex session starts under `workspace-write`.
- Trace:
  1. `prepareLaunch` (`internal/shuttleengine/tenter.go:513-518`) calls `engine.Prepare` before `launchWithTenter`.
  2. `Prepare` reaches `readyHome`, then `configuredWritableRoots`, which drops a folder that does not exist (`codexengine/config.go:195-197`).
  3. Only afterwards does `launchWithTenter` reach `tenting.ForAgent`, which creates the caches (`tenting/tenting.go:437`).
- Result: that session's line omits both agent caches, so F1's symptom (go cannot write its caches) remains for that one session.
- Scope: any earlier tented start on the machine creates the folders, so later launches include them. I found no cache creation ahead of `Prepare` on the launch path. `OpenLaunch` also computes its roots in `readyHome`; I did not trace whether `open.go` creates the caches after it.

Nothing else found:
- **Credential test:** the new single `path.Match` is correct for a grant equal to, above or beneath the credential directory, for `~` and `~/`, and for absolute and `${...}` paths. No current grant is flagged, and the three added grant forms made it fail.
- **Template test:** it failed with the old default restored.
- **Renamed autorun test:** nothing else references the old name.

Calls made:
1. A grep for the callers of `createGoCaches`, `ForAgent`, `tentConfinement` and `prepareLaunch`, with the lines around `tenter.go:145`. My context lacked whether anything creates the caches before `engine.Prepare`.

No throwaway repositories created.
