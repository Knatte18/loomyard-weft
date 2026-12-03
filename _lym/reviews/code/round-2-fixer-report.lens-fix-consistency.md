```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1, F3, F6 and file-split change set. Findings below; none is BLOCKING or MEDIUM.

1. **LOW**: `internal/driftengine/verify.go`, `changedSince` doc, and `internal/driftengine/verifywindow.go`, the `changeTime` message. Both still speak of a halt of a *returned* session, but a halt time is now also recorded for a session that never returned and whose chair is gone.
   - The `changedSince` doc still reads "so a change made after the guard halted a returned session reads as another process's". The lines added below it say a window also ends with no live chair.
   - The message reads "after the guard halted the returned judge session at %s". The rewritten `changeTime` doc and the `GuardHalt.At` doc say "no longer running" and "had stopped".
   - The existing assertion in `verify_test.go` pins the message wording, so the doc sentence is the cheap fix. Changing the message means updating that assertion and the new comments together.

2. **LOW**: `internal/battenshed/seamchild.go`, twins of the new "kept file" behaviour left unchanged. The producer now writes a kept file (the laid document) but deliberately leaves it out of the record.
   - `writeRunSettings` doc still says "The record names every file such a Call may have written." That is false for a kept module's file written by an interrupted Call.
   - The same doc says "A local file this producer never wrote is never removed", while a kept file is written and still never removed. The new sentence beside it and `doc.go` say "made".
   - The docs of `writtenOverridesPath` and `recordWrittenOverrides` still say "the modules whose local override this producer wrote". It is now only those whose file it made.
   - The `TestSeedChild_RunSettings` doc ("keeps every file it never wrote") has the same wording. It also says nothing of a named module's existing file keeping its keys.

3. **LOW**: `internal/battencli/runsettings_test.go`, file header. It still says the file "table-drives Seed-Child's prepare step against a profiles.yaml under t.TempDir". The file now also holds `TestLayLocalOverride`, which covers the lay step and reads no profiles file. The source file's header was updated and this one was not.

Checked and consistent:
- The `records.go` `CheckedAt` and `EndedAt` docs agree with the restored `resumeJudgeSession`.
- The `driftengine/doc.go` window paragraph and the `summary.md` #382 and #378 sections match the code.
- `internal/runprofile/doc.go` and `docs/overview.md:588` describe seeding at a level the change does not falsify.
- No other reference to the moved `chooseCap`/`longWait` names a file.

I created no throwaway repository.

Tool calls:
- grep for "local layer"/"lost" text and "returned session" wording, plus `chooseCap` in `gatecli/doc.go`: my context held no search of docs and sibling packages for twins.
- grep of `docs/overview.md`, `internal/runprofile/doc.go` and `internal/boardcli/runsettings.go` around the seeding descriptions: those passages were not in my context.
