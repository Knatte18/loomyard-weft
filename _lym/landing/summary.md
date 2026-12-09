# Read run reports from origin's archive tags as well as the local ones

Housekeeping deletes a local `archive/<slug>/*` tag once it is past `fabric.archive_tag_retention_days` and origin holds it at the same commit.
The run reports and the gate report's fixer tally read only the local tags, so a run older than the retention dropped out of every report.
They now read origin's archive tags as well, and runs past the retention report again.

## What changes

- New `fabricengine.RecordsArchiveTags(recordsRoot, slugs...)` lists the records repository's own archive tags plus those only its origin holds, ordered by committer time, then name.
  With slugs given it keeps only those slugs' tags.
  It lists origin's tags with `git ls-remote`, fetches by SHA, with `--no-tags`, the commits it lacks, and dates each origin-only tag from its commit.
  The fetch writes no branch, tag or remote-tracking ref.
- `reportengine.Open` lists its tags through it, so every verb built on `Open` sees the older runs:
  `lym report` convergence, timing, cost, raddle, landed, fixers and digest, and `lym retro`.
  `replies` does not open a snapshot and is unchanged.
- `gatecli`'s `readSlugFixers`, behind `lym gate report`'s fixer tally, calls it with the reported slugs.
- Help texts and package docs of `reportcli`, `reportengine` and `gatecli`, and `docs/overview.md`, drop the read-only and writes-nothing claims.
  They now say the verbs read origin's archive tags too and fetch the commits only origin holds.
- `pattern/PATTERN-pair-remote.md` now states that the run reports and the gate report's fixer tally read origin's archive tags too, and write no tag for them.

## Design decisions

- A records repository with no origin configured (`gitrepo.ErrRemoteNotConfigured`) lists its local tags alone.
  Any other failure to read origin's config, and a failed `ls-remote` or fetch, is an error.
  A report never silently drops runs, so an unreachable origin now fails the report verbs and `lym gate report` instead of returning local tags only.
- Only the commits the repository lacks are fetched, and none is fetched when origin holds no extra tag, so a hub whose tags are all local runs `ls-remote` and nothing more.
- The fetch is the verbs' one write to a repository: they still write no branch or tag and make no commit.

## Check by hand

- Run `lym report landed` and `lym report convergence` on a hub whose housekeeping has deleted local tags past retention, and confirm the older runs appear and no `archive/` tag is created locally.
- Run a report verb with origin unreachable and confirm it fails naming the `ls-remote`, instead of hanging or returning a partial report.
- Confirm that no help text or doc of a verb built on `reportengine.Open`, nor `lym gate report`'s, still says the verb is read-only or writes nothing.
  The texts under `internal/reportcli`, `internal/reportengine/doc.go`, `internal/gatecli/doc.go` and `internal/gatecli/report.go` changed late and deserve a close read.

The new behaviour is tested in `internal/fabricengine/broadflows_test.go` (`TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`):
after housekeeping drops an expired pushed tag, `RecordsArchiveTags` lists it and a tag only origin holds, each dated by its commit, and writes no local tag for the origin-only one.

## Merge danger

**Door:** two-way
**Blast radius:** reports
