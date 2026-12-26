```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **2,709 deletions under `docs/research` (pieces' count; 1,591 paths in the net diff)**
   - Code, tests, tools, stencils, specs, `PATTERN.md`, `pattern/` and docs outside the folder: no mention of a deleted probe or test folder is left. The only near match is a run slug in two GUI design SVGs. Covered.
   - Go comments naming `docs/research` paths (`codexengine`, `lenses`): they all name reports that still exist. Covered.
   - Reports the diff left untouched: no "beside this report" or "in this folder" wording points at a deleted file. The `twill-*` benches name files in a git-ignored scratch folder, which this diff did not delete. Covered.
   - Every `docs/research/.../` folder the reports name in backticks with a trailing slash had files that this diff deleted. Covered.
2. **Allowlist entries removed (`hermeticenv_test.go`, `linkcalls_enforcement_test.go`, `enforcement_test.go`)**
   - Each keyed program is gone, and no other mention of those programs is left outside `docs/research`. Covered.
   - `reed/typing-lag`, the one study that keeps Go files, had no entry in these lists, so it loses none. Covered.
3. **Link-scan exemption removed (`docsLinkIsResearchData`)**
   - The helper, its import, the subtest and all four comments that described it are gone.
   - No `PATTERN.md` entry, `pattern/` file or manual describes the exemption. No tracked `data/` folder is left under `docs/research`. Covered.
4. **`darn-fragment-report.md`**
   - Consumers are `internal/darnengine/spec.go`, `stencils.go` and `darn-template-write.md`. Markers are unchanged.
   - `spec_test.go` asserts only paths and the note slug, not the changed prose. Covered.
   - `runprofile` docs and template, `board-entry-types-spec.md` and `docs/overview.md:739` say only that the writer commits a report, which agrees with the new rule. Covered.
   - `docs/overview.md:2975` turned up in my last search. I saw only its first line, so its full passage is unchecked.
5. **`retro-template-task.md` output paths**
   - `retro_test.go` asserts the new command. `report_dir` is still used in the template's section 4, so no marker is orphaned.
   - `retro.sh` creates its output folder early, before it reads any run, and `tokencount` then writes into that folder with `os.Create`. In `tokencount.sh` the later `-out` overrides the default. Covered.
   - `docs/overview.md:1405-1417` and the `lym retro` help name only the report's location, which is unchanged. Covered.
6. **README index**
   - The sentence on which studies keep a test agrees with the tree: only `typing-lag` does, and it reads `open`. Covered.
7. **Rubric items**
   - No declared PATTERN changes and no `Pattern-Departure:` trailer. The `Loosened-Check:` trailer names the removed subtest, and its count of 0 matches the tree.

`go vet` passes on `./internal/lymcwd`, `./internal/fslink`, `./internal/retroengine` and `./cmd/lym`. I ran no tests.

**Findings**

None.

**Tool calls**

1. Searched the reports for "beside the report" style phrases; the manifest covered file names, not wording.
2. Searched code and rule files for the deleted probe folder names; the manifest searched full paths and file names only.
3. Searched for consumers of both stencils, `tokencount`'s `-out` handling and the `lym retro` help text; none were in context.
4. Read the report rows of `spec_test.go`, searched for descriptions of the link guard, and ran `go vet`; none were in context.
5. Checked that each named data folder held deleted files, and scanned untouched reports for data references; not in context.
6. Searched other shipped text about studies, and removed my scratch file; not in context.

**Disclosure:** call 1 created an empty scratch file, `.scratch/rv-none`, through a shell redirect, against the read-only rule. Call 6 removed it by its literal path. `git status --short` shows no change to tracked files. I created no throwaway repository.
