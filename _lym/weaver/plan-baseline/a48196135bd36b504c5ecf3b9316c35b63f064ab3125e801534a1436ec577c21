# Card 24 — file-length-over-the-module

**Edit:**
- `cmd/lym#fileLengthRoots`
- `cmd/lym#TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`
- `PATTERN.md`
- `pattern/PATTERN-file-length.md`

**After:**
- `21-scans-walk-the-module`

**Intent:** Bind the module's production files to the line cap.

`fileLengthRoots` becomes `scankit.SourceRoots()`, and the comments of the file name `lymnet/` beside `internal/` and `cmd/`.
The test asserts that its walk yielded a file under `scankit.NetworkModuleDir`, so the module cannot drop out of the scan unseen.
`TestFileLength_FailuresNameTheFix` already fails an unlisted file of 1001 lines, whatever its directory, so it gains no row.
The test stays `tier0` and adds under 1 second to one `tier0` run.
No module file is over the cap, so the ratchet gains no entry.

The entry's line in `PATTERN.md` becomes:

```markdown
- `PATTERN-file-length` — Production Go file under `internal/`, `cmd/` or `lymnet/`: at most 1000 lines; a file the ratchet lists may only shrink. (test) — [background](pattern/PATTERN-file-length.md)
```

The background's rule, enforcement and bounds name `lymnet/` the same way.

**ImpactSummary:** One guard covers one more root; every current file passes.
