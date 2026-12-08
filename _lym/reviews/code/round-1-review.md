---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportcli/cli.go:111
    summary: The report verbs' help texts and package docs still say the reports are read-only and write nothing, though every verb built on reportengine.Open, and the gate report's fixer tally, now runs git ls-remote against origin, fetches commits into the records repository, and fails when origin is unreachable.
    fix: "In each of these texts, replace the read-only or writes-nothing claim with what the verb now does, in the words the landed help already uses (it reads the archive tags the records repository or its origin holds, fetching the commits only origin holds): internal/reportcli/cli.go:41-42 (the report group's Short and Long), internal/reportcli/cli.go:111, internal/reportcli/fixers.go:34, internal/reportcli/raddle.go:30, internal/reportcli/cost.go:36, internal/reportcli/digest.go:65, internal/reportcli/timing.go:48, internal/reportcli/doc.go:1, internal/reportengine/doc.go:1 and the file header of internal/gatecli/report.go:1. Keep \"writes files only under <dir>\" style claims about the working tree where they hold; drop only the claim that nothing is written or that the verb reads local history alone."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/snapshotrecords.go#RecordsArchiveTags
    summary: Any RemoteURL error, not only a missing origin, makes RecordsArchiveTags return the local tags alone, so an unreadable config silently drops every origin-only run from a report, against its own doc and the change's stated rule that a report never silently drops runs.
    fix: "In RecordsArchiveTags, replace `if _, urlErr := repo.RemoteURL(originRemoteName); urlErr != nil { return local, nil }` with a branch that returns local only when errors.Is(urlErr, gitrepo.ErrRemoteNotConfigured), and otherwise returns fmt.Errorf(\"read the origin of %s: %w\", recordsRoot, urlErr). gitrepo.ErrRemoteNotConfigured is exported and RemoteURL wraps it both for a missing remote and for one with no URL (internal/gitrepo/remote.go:88-104); the file already imports errors and gitrepo."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/snapshotrecords.go#RecordsArchiveTags
    summary: The fetch names every origin-only tag's commit, including commits the store already holds, so once housekeeping has expired tags every report (and dobby's six-hourly timing medians) contacts origin and holds the remote-refs lock even when nothing is missing, where SlugRecordsTags fetches only missing SHAs.
    fix: "In RecordsArchiveTags, after slices.Compact(commits), drop each commit for which repo.SHAExists(commit) is true (slices.DeleteFunc(commits, repo.SHAExists)), and run the FetchWithArgs call only when commits is non-empty; keep the per-tag Log loop over originOnly unchanged. Update the doc sentence to say the commits of origin-only tags the repository lacks are fetched."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:174
    summary: The rewritten sentence names lym report and lym gate report as the readers of origin's archive tags, but lym retro and dobby's timing medians read them through reportengine.Open too, and an enumerated reader list goes stale with the next caller.
    fix: "Rewrite the sentence to name the group instead of the verbs: \"the run reports and the gate report's fixer tally read the local ones and those only origin holds, fetching the commits of the latter by SHA and writing no tag for them.\""
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/doc.go:18
    summary: "\"writes no file or ref\" is followed by \"Its one write is Open's fetch\", and that fetch writes object files and FETCH_HEAD, so the first clause contradicts the second."
    fix: "Merge the two lines into one claim: \"The engine's one write is Open's fetch, through fabricengine, of the commits of the archive tags only origin holds; it writes no other file or ref, takes no lock of its own and makes no commit.\""
---

The diff makes the change the board entry asks for: `fabricengine.RecordsArchiveTags` lists local and origin-only archive tags, fetches the origin-only commits by SHA with `--no-tags` under the remote-refs lock, and both `reportengine.Open` and `readSlugFixers` read through it.
The run-unit sentence in `internal/reportengine/doc.go` and `PATTERN-pair-remote`'s report sentence, which the earlier ruling wrote, are rewritten to match.
Name forms agree in a one-repository hub: `remoteTagsUnder` maps each advertised ref through the store's namespace back to `refs/tags/archive/…` and strips `refs/tags/`, the same short form `TagRefs` and `fabriclayout.ArchiveTagSlug` use, as housekeeping already relies on.
Annotated tags peel on both sides, the depth argument 0 matches `SlugRecordsTags`, and `readGoGit` re-syncs packs, so `Log` sees the fetched commits.
The broad flow test extends the existing housekeeping case and pins the dropped tag, the origin-only tag, their dates, the slug filter and the absence of a local tag.
The change description's claims hold against the diff, and its `two-way` door and `reports` blast radius fit: the change pushes nothing, changes no record format and deletes nothing.

### [MEDIUM] Report help texts still promise read-only, write-nothing verbs

**Location:** `internal/reportcli/cli.go:111`, with the sibling texts the fix lists.

**Issue:** Only the `landed` help was updated.
Every other `lym report` verb, `lym retro` and `lym gate report` now runs `git ls-remote`, writes fetched objects into the records repository and fails when origin is unreachable, while their help still says they write nothing or are read-only.
The diff's own `reportengine/doc.go` counts the fetch as a write, so the texts disagree with it.

### [LOW] A RemoteURL failure other than a missing origin is swallowed

**Location:** `internal/fabricengine/snapshotrecords.go#RecordsArchiveTags`

**Issue:** The no-origin branch triggers on any `RemoteURL` error.
`RemoteURL` marks a missing origin with `gitrepo.ErrRemoteNotConfigured`, so a config read failure is indistinguishable here from a store without origin, and the report then silently omits every run older than the retention.
`SlugRecordsTags` shares the pattern; this finding covers only the new function.

### [LOW] The fetch names commits the store already holds

**Location:** `internal/fabricengine/snapshotrecords.go#RecordsArchiveTags`

**Issue:** Every origin-only commit is passed to `git fetch`, held or not.
The result is the same, but each report, including dobby's automatic timing medians through `reportcli.ComputeTiming`, contacts origin and holds the remote-refs lock that background pushers wait on, even when no object is missing.
`fetchSHAIfMissing` in the same file already skips held SHAs.

### [LOW] PATTERN-pair-remote lists only two readers

**Location:** `pattern/PATTERN-pair-remote.md:174`

**Issue:** `lym retro` (`internal/retrocli/cli.go:230`) and dobby's timing medians (`internal/beamcli/dobbydeps.go:1009`) also read origin's archive tags through `reportengine.Open`, so the sentence is incomplete, and naming verbs ties it to the current callers.

### [NIT] reportengine doc contradicts itself on writes

**Location:** `internal/reportengine/doc.go:18`

**Issue:** The doc says the engine writes no file, then names the fetch as its one write; the fetch writes object files and `FETCH_HEAD`.

## Rejected

- code-correctness F2, an origin archive tag whose target is no commit fails the report while a local one is skipped: every archive tag is written by lym on a commit, so the state the finding needs cannot arise, and code-quality rules out handling it.
- Argument length of the one fetch naming every origin-only SHA: each SHA is a separate argument well under Linux's per-argument limit, and the total stays far below ARG_MAX for any plausible archive; F3 shrinks it further.
- Pruning racing a report: freshly fetched objects carry a current mtime and housekeeping prunes only unreachable objects older than a day, so a report never loses commits it just fetched.
- `readSlugFixers` with an empty slug list: its only caller calls it only when the slug list is non-empty (`internal/gatecli/report.go:106`), and `ComputeSlugFixers` filters by slug as well, so the tally keeps its meaning.
