```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case run, and whether it is correct**

- `ComputeSlugFixers`, empty `slugs` (nil): `wanted` is empty, so `refs` and `episodes` are empty and it returns `[]SlugFixers{}`, `[]Finding{}`, nil. JSON renders `[]`. Correct.
- `ComputeSlugFixers`, the slug `kept` with tag T and branch `kept-weft` holding the same strand `b` (T: no status; branch: dead, timeout, handed-back). Tags are read first and then branches, so `episodes[kept][Darn-Write][b]` ends up holding the branch record and `b` counts once with the newer state. Correct.
- `ComputeSlugFixers`, two archive tags of one slug, such as a diverged origin tip tag beside the teardown tag. `TagRefs` sorts them oldest commit first, so the newer tag's record of a strand wins. Correct.
- `ComputeSlugFixers`, tag `archive-owner/x/abc`: `TagRefs("archive/")` filters it out. A malformed `archive/x` makes `ArchiveTagSlug` return false, so the tag is skipped silently. `ComputeFixers` would report that case as a finding. It is acceptable for a per-slug reader, since such a tag names no wanted slug. Correct.
- `ComputeSlugFixers`, branch `main-weft`: `pairSlug` gives `main`, which is skipped unless `main` is a reported slug. Branch `x-weft` with no kept directory: `SubdirsAtRevision` gives an empty list, as it already did for tags without fixers. Correct.
- `ComputeSlugFixers`, a since filter with `SpawnedAt` = "": the parse fails, so the episode is kept and adds no time, as the doc says. With `SpawnedAt` before since it is dropped. A zero since drops none. A row whose episodes are all dropped (Plan-Write in the test) emits no tally because `Episodes == 0`. Correct.
- `ComputeSlugFixers`, a ref read error: it returns nil, nil, err, and the caller returns before using the partial state. Correct.
- `ComputeSlugFixers`, a records file that does not decode on a branch: the finding names the branch and the rest of the ref counts. Correct.
- `readKeptFixers`, visit directory `junk`: it becomes a finding and the loop continues. A missing `records.json` (`ErrPathNotAtRevision`) is skipped. Any other read error is returned wrapped with the ref name. Correct.
- `ComputeFixers` refactor, one tag with two records files under one row: before, the tally was summed per file; now the records are appended and then tallied per row, which gives the same counts. `sortedKeys` gives the same order as the old inline sort, the `Findings` append is unchanged, and a tag with no rows adds no `Runs`. Its output is unchanged. Correct.
- `sortedKeys`, a nil map: it returns an empty slice. Correct.
- `reportedSlugs`, a record with an empty slug: excluded. A zero since excludes nothing, since `Start.Before(time.Time{})` is false. Filtering by slug or since matches `runReport`'s filter because both go through `reportKeeps`. Correct.
- `reportKeeps`, slug "" and since zero: true. Slug "s2" against a record with slug "s1": false. Correct, and it is the old predicate negated.
- `runReportVerb` outside a hub: fixers keeps empty non-nil slices, so the envelope holds `"fixers": []` and `"fixer_findings": []`. Correct.
- `runReportVerb` inside a hub, `readSlugFixers` failing: the whole verb fails and prints no gate rows. See F1.
- `readSlugFixers`, zero slugs inside a hub: it still resolves the records repository and lists every tag and branch. A `BranchRefs` error on any branch, whatever its slug, fails the report. See F1.
- `runReport`, fixers passed through: the tallies and findings are emitted as they are. Correct.

**Findings**

**F1. LOW, design, `internal/gatecli/report.go:101-106`**
A failure of the fixer read now aborts all of `lym gate report`, including the gate rows it printed before this change, and the message says to re-run the same command, which cannot help when the failure persists.
- `BranchRefs` errors when any local branch tip is not a commit (`internal/gitrepo/historyreads.go:99-101`), including a branch of a slug the report does not name.
- The read runs even when `reportedSlugs` returns no slug (`report.go:103`, `report.go:118-131`).
- Fix: skip the records repository read when there are no slugs, and either report a fixer read failure as a finding or name a fix in the message, so the gate rows still print.

**F2. NIT, consistency, `internal/reportengine/fixers.go:219` and `fixers.go:237`**
For a finding read from a records branch, `Finding.Tag`, serialized as JSON key `tag`, now holds a branch name such as `kept-weft` (the test asserts this at `fixers_test.go:256`). Consumers of `fixer_findings` read a branch under a key called `tag`. The help text at `report.go:52` does not say that the key can name a branch.

No throwaway repositories were created.

No tool calls were made.
