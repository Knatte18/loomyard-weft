```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1, F2 and F4 that the fixer carried out as proposed, and say where each one is wrong or breaks something.

Findings:

- **LOW**: the F1 notice suffix in `internal/dobbyengine/landnotice.go#landNoticeLine` (`; its change description is in the run's records as <path>; lym report landed --slug <slug> --extract <dir> restores it`). The orch may get the line before the verb has anything to restore.
  - `rememberRuns` decides the line once `run.PastLand` is set. A run whose `Worktree-Teardown` row is still running already has that flag: `TestLandNotices` builds this case as the `tearingDown` fixture, `State: runStateRunning, Producer: "Worktree-Teardown", PastLand: true, Landed: true`.
  - `lym report landed` lists only archive tags (`internal/reportengine/landed.go:72-76`, `fabriclayout.ArchiveTagSlug`). Teardown writes the tag (`fabriclayout.ArchiveTagName`, `internal/fabriclayout/refnames.go:47`).
  - Unverified: I did not read whether the tag is written before dobby can list the run in that state. If it is not, an orch acting on the line at once finds no run for the slug.
  - Low-cost fix: word the suffix as "once the run is archived", or accept the gap.
- **LOW**: the F2 sentence in `contracts/orchrole/orch-role.md` under `## After landing`: "sent when the task's `beam.land_notice` reads on, bar the two lines below sent whatever it reads". "The two lines below" points at nothing exact.
  - The list below opens with "After a run lands, amend the board entries it superseded", so the motif bullet and the empty-landing bullet are not the first two items. A reader has to work out which two lines are meant.
  - Fix: name them, as in "bar a motif run's Sketch line and an empty landing's line, sent whatever it reads".

No other case found:
- F1's path `_lym/landing/summary.md` is what `commitDescription` commits.
- `extractedSubtrees` includes `loomengine.LandingDirRel()`, so an extract writes the file at that tree-relative path under `<dir>`.
- `summaryparser` imports nothing internal, so `battencli` gets no import cycle.
- F4's doc edits match `rememberRuns`.

Throwaway repositories: none created.

Tool calls:
1. Grepped `ListLanded`, `ExtractLanded` and the archive-tag users in `internal/reportengine/landed.go`: my context lacked how `report landed` matches a slug and what it extracts.
2. Grepped the `ArchiveTagName` definitions in `internal/fabriclayout/refnames.go`: my context lacked which slug the archive tag carries.
