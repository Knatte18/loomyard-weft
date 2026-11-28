```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F5).

1. **MEDIUM**, `internal/websterengine/doc.go:152-153` and `internal/websterengine/geometry.go:59` (left unchanged by F1): both still state the keep rule from before F1, which the code no longer holds.
   - `doc.go` says "A changed friction note (Geometry.FrictionDir) clears as written: the way forward never restores one, since the restore would delete a note that commit lacks."
   - `geometry.go` says "An audit's way forward keeps a changed note there rather than restoring it".
   - A deleted note counts as changed. `isKeptFrictionNote` now returns false for it, so the way forward restores it and `accept-audit` refuses (the `DeletedFrictionNote` row).
   - The fixer updated the twin comments in `findingtext.go`, `auditledger.go`, `runlevel.go` and the help text, but not these two.

2. **LOW**, the `internal/webstercli/acceptaudit.go` help line "An edited friction note there clears as written; never restore it." (the fixer's own wording for F1's behaviour): it no longer plainly covers a new, uncommitted note.
   - A new note is the case the keep exists for, such as `webster-master.md` in the `UncommittedFrictionNote` row.
   - A reader could take a new note to be outside "edited" and `rm` it. The old "changed" covered it.
   - "A new/edited friction note there …" is 3 bytes longer than the original "A changed" line, which by the gate's 2007-byte measurement of the longer variant puts `Long` at about 1999, under the 2000 cap.

For F2, F3 and F5 as proposed I found no case where the proposal is wrong or breaks something.

Tool calls:
- One `grep` of `internal/websterengine/doc.go`, `geometry.go`, `internal/webstercli/doc.go` and the docs directories for friction-note text. My context lacked these files, and the fixer's earlier grep filtered line by line and did not show them.
