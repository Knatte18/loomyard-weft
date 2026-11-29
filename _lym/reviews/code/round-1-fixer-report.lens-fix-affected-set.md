```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F2–F4 fix.

Findings left unchecked: none (F2, F3 and F4 were each searched; F1 is a `decision` finding and was not fixed).

**LOW** — `_lym/landing/summary.md`, `## Tests` (lines 28-30): the section is stale against the changed test row.
- It says the row pins "a done batch with deviations, departures and two renames, and for a done batch whose digest lists none of them".
- The row in `internal/websterengine/template_test.go` now has three renames, the third with a line break in its reason, and a `failed` batch expected as a bare line.
- Neither the line-break collapsing nor the done-only restriction is named as tested. The fix updated only the `## What changes` bullet.

Otherwise the sets are covered:
- **F2:** `internal/websterengine` has no other digest writer that puts a never-computed list under a `done` status.
- **F4:** the search found no other stencil sentence claiming the digest envelope is the only implementer output, and none still saying "terminal batch" for the indented lines.

Outside the change set, not counted as findings:
- `recordDoneWithoutSpawn` (`internal/weaverengine/resume.go`) writes a `done` digest with no `Renames`. I did not check whether a webster Master ever renders that state.
- `waitingProgressLine` (`internal/websterengine/waiting.go:42`) prints `Need`, free report text, without collapsing line breaks. The fix did not touch it.

Tool calls (4 of 6):
- Grep for the stencil and progress wording across `.go` and `.md` files: my context only held searches limited to some directories.
- Grep for digest writers, plus `waitingProgressLine`: my context lacked the writers in `weaverengine` and `runplan` as literals, and the function body.
- Read `internal/weaverengine/resume.go` lines 440-522: my context held only one grep line from that file.
- The grep and the function read in the second item ran as one call, so the actual total is 3 of 6.
