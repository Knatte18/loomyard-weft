```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads or describes it, then whether the diff leaves it right.

**Per change, the affected set:**

- **`fabricengine.RecordsArchiveTags`, new.**
  - Callers are `reportengine.Open` and `gatecli.readSlugFixers`: covered.
  - The file header of `snapshotrecords.go` is updated: covered.
  - The `fabricengine` doc names no file for these reads: no change needed.
  - `PATTERN-gitrepo-client-boundary` requires a fetch under the remote-refs lock. `FetchWithArgs` takes it, and line 83 allows a no-ref fetch without the lock, so taking it is only stricter: covered.
  - The rebuild of the go-git pack index after the fetch, which `Log` relies on, is held by `readGoGit` (`gogit.go:344`, `354`): covered.
- **`reportengine.Open` now reads origin and fetches.** Every caller now reaches the network and writes objects:
  - `reportcli` `cost`, `digest`, `landed`, `raddle`, `fixers`, `timing` and the report in `cli.go`;
  - `retrocli.landedRuns`;
  - dobby's automatic `timingMedians`, through `beamcli/dobbydeps.go:1009` and `reportcli.ComputeTiming`.
  - Of the help texts, only `landed` is updated. The others still say "writes nothing" or "read-only" (finding 1).
  - `PATTERN-pair-remote`'s new sentence names only two of the readers (finding 2).
  - Dobby's failure path keeps the earlier medians and retries (`runstall.go:309-313`): no doc goes wrong.
- **`Sources.Tags` doc and `Open` doc.** Updated: covered.
- **`reportengine/doc.go` run unit and write statement.** The run-unit text is updated. The write sentence is slightly loose (finding 3).
- **`readSlugFixers`.**
  - Its doc is updated: covered.
  - Its caller only calls it with a non-empty slug list (`report.go:106`), so the variadic's "no slugs means all tags" case never arises: no finding.
  - The gate report's Long help and file header still say read-only (finding 1).
- **`landed` help text.** Updated: covered.
- **`PATTERN-pair-remote` sentence.**
  - The `PATTERN.md` index line ("only housekeeping expires local archive tags") is still true: covered.
  - The sentence's list of readers is incomplete (finding 2).
- **`archive_tag_retention_days`.** The config template comment and `config.go` speak of local tags only, which is still true: covered.
- **Declared PATTERN changes.** The directive declares none, so nothing is owed.
- **Commit message.** It matches the diff. No `Pattern-Departure:` trailer is needed, since no rule forbids this way.

**Findings:**

1. **MEDIUM, consistency.** Location: `internal/reportcli/cli.go:41-42` and `:111`, `fixers.go:34`, `raddle.go:30`, `cost.go:36`, `digest.go:65`, `timing.go:48`, `reportcli/doc.go:1`, `reportengine/doc.go:1`, `gatecli/report.go:1`.
   - Summary: these help texts and docs still call the reports read-only or say they "write nothing". Every one of these verbs now goes through `reportengine.Open` or `RecordsArchiveTags`. That means a `git ls-remote`, a fetch of commits into the records repository, and failing when origin cannot be reached.
   - Only the `landed` help was updated. The new `reportengine/doc.go:18-19` itself counts the fetch as the engine's write, so these texts now contradict it.
   - Evidence: the grep results for those lines; diff 004 at `doc.go:18-19`; diff 003.
2. **LOW, consistency.** Location: `pattern/PATTERN-pair-remote.md:174-175`.
   - Summary: the rewritten sentence lists "`lym report` and `lym gate report`" as the readers of origin's archive tags. `lym retro` (`retrocli/cli.go:230`) and dobby's automatic timing medians (`beamcli/dobbydeps.go:1009` → `reportcli/timing.go:135`) read them through `reportengine.Open` too.
   - Naming the group, "every run report built on `reportengine` or the gate report's fixer tally", would stay true when readers change.
   - Evidence: diff 005; the `grep reportengine.Open` results.
3. **NIT, consistency.** Location: `internal/reportengine/doc.go:18-19`.
   - Summary: "writes no file or ref" next to "its one write is Open's fetch". The fetch also writes the `FETCH_HEAD` file, so the first clause is not strictly true.
   - Evidence: diff 004; `FetchWithArgs` at `gitrepo/remoterefslock.go:82`.

**Tool calls:**

1. Grepped for docs that describe local-only archive tag reads, and for the `fabricengine` imports in `reportengine` and `gatecli`. The manifest did not cover rule documents or specs beyond those already listed.
2. Grepped the `reportengine` seam test, the `fabricengine` doc and the fetch rules in `PATTERN-gitrepo-client-boundary`. That background file was not yet read.
3. Read the go-git pack-index rule in the `PATTERN-gitrepo-client-boundary` background and `readGoGit`. This checks that the `Log` after the fetch sees the new pack, which the manifest had not covered.

I created no throwaway repository.
