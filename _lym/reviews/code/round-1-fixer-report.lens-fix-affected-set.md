```yaml
lens: fix-affected-set
outcome: reported
```

Checked the fix-affected-set lens: reran the set searches behind the review's findings against the changed tree.

**Unchecked list:** no search rerun for F5 or F6; I checked those only against the diff already in context. F3, F4, F8, F11 and F15 do not have a set as their premise.

**Findings**

1. **MEDIUM:** the rewritten sentence under `# Required seams` in `internal/fabricengine/doc.go` (F12): "The push, the origin reads and the origin reconcile reach run records, run locks and status records only through seams installed once per process."
   - The code does not hold this for the push. A rejected records push goes `retryWeftPush` (`internal/fabricengine/pushclassified.go`) → `takeoverStop` or `primePushTakeovers` (`internal/fabricengine/takeover.go:108`, `:163`) → `ReadUpstreamTakeover` (`takeover.go:90`, called at `:112` and `:137`) → `originStatusAtTip` (`takeover.go:95`).
   - `originStatusAtTip` (`internal/fabricengine/handover.go`) decodes the record directly with `shedengine.ParseStatusTolerant`, not through the installed codec.
   - F12's proposal named `takeover.go` as a file that still decodes shed status, yet kept "the push" in the limited claim. The sentence needs to except the push's takeover check.

F1, F2, F7, F9, F10, F13 and F14 showed no missed member. The F9 parse text matches the base's `parse <statusPath> at <tip> in <root>`.

**Tool calls**
- Grep of `internal/fabriccore` for flag, ref and remote literals (F1): my context lacked a package-wide literal search.
- Grep of `boardengine` and `fabricengine` tests for report lookup loops, entry JSON and seam stand-ins (F2): my context held only some of those test files.
- Loop over the push fact fields for ones no rule reads (F14): no such search had been run after the edit.
- Grep and base diff for status parse errors (F9): my context did not show the base's removed lines.
- Grep for seam claims in docs and for the `Field` constants against the reader's cases (F12, F13): my context lacked the constant list.
- Grep of `takeover.go` callers, with the diff naming the file that held the removed parse line (F12, F9): my context showed only one line of `takeover.go`.
