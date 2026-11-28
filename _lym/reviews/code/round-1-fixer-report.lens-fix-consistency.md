```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1–F5 change set agrees with its surroundings.

1. **MEDIUM** — `internal/websterengine/doc.go:152-153`, a twin left unchanged.
   - The package doc still says "A changed friction note (Geometry.FrictionDir) clears as written: the way forward never restores one, since the restore would delete a note that commit lacks."
   - A deleted note counts as changed (`recordsSideStatus` compares absence as content). Since `84f591617`, `isKeptFrictionNote` returns false for it, so it is restored and accept-audit refuses. The row `DeletedFrictionNote` pins this.
   - The doc should say "a changed note that exists", and "could delete", as the `noteKeptFriction` comment now does.

2. **LOW** — `internal/websterengine/geometry.go:59`, the same stale twin.
   - The `FrictionDir` field doc says "An audit's way forward keeps a changed note there rather than restoring it".
   - A deleted note there is a changed one, and it is now restored.

3. **MEDIUM** — the `accept-audit` help in `internal/webstercli/acceptaudit.go`: "An edited friction note there clears as written; never restore it."
   - The code keeps any changed note that exists, including a new, uncommitted one (row `UncommittedFrictionNote`). A new note is the case where a restore means `rm`.
   - "Edited" drops that case. The sentence just before it says a path clears when "unchanged, absence included", so a reader would expect a new note to refuse and might remove it.
   - "A new/edited friction note there clears as written; never restore it." covers both. By my count it makes Long 1999 bytes against the 2000 cap, inferred from the 2007 failure and not run.

Nothing else disagreed in what I checked: the `AcceptPendingAudit`, `pendingPathsWayForward`, `splitRecordsSidePaths` and test doc comments.

Tool calls:
- grep for friction and records-side mentions across the websterengine, webstercli and hubgeom files and the docs: my context did not hold the twins.
- read `internal/websterengine/doc.go:120-164`: the package doc was not in context.
- read `internal/websterengine/geometry.go:56-62`: the field doc was only partly shown by the grep.
