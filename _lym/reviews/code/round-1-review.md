---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: docs/research/typescript-hub-trial.md:80
    summary: "The report says each finding is filed as a board note under the slug given, but `ts-tier-go-notices` no longer exists on the board: triage merged it into the task `tenting-read-fails-closed` at 07:58:17Z, forty seconds after the report's commit, and `ts-worktree-no-node-modules` and `fresh-hub-reconcile-notice` were turned into draft tasks at 08:00Z."
    fix: "In docs/research/typescript-hub-trial.md, change line 80 to say each finding was filed as a board note under the slug given, and add one line to the `ts-tier-go-notices` bullet (lines 86-88) saying the note was merged into the task `tenting-read-fails-closed`, whose `Go notices on a non-Go hub` section carries it. Leave the preamble's status at open: no change from the study has landed."
  - id: F2
    severity: LOW
    class: design
    location: docs/research/typescript-hub-trial.md:63
    summary: "The Test reach and Red-first rows leave out the fixer's two `--targets` gate calls at 08:53. The first failed 1 of 6 on the new accented-word test, and the second passed 6 of 6 before the fixer's computed re-run. So the report shows neither that the fixer showed its test red before the fix nor that those two calls named their own target."
    fix: "In docs/research/typescript-hub-trial.md, extend the Test reach row (line 63) to say the fixer also made two gate calls naming `src/top.test.ts` itself, and add one sentence under the table (after line 73) saying the first failed 1 of 6 on the accented-word test and the next passed 6 of 6 once the tie-break was fixed. Also say that this red-then-green order came from the fixer alone, not from lym's red-first check, which judges only a `bug` run. The figures come from the gate run records `20261211T075317Z-tier0-1045948.json` and `20261211T075327Z-tier0-1051526.json` under the ts hub's `_bolt/.lym/gate/runs/`."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/typescript-hub-trial.md:40
    summary: "\"What ran\" never says who seeded the code repository and ran its pre-push `npm install`, `tsc` and `vitest` checks, or that the trial's own session watched the ts run read-only. The report's \"the writer\" always means the ts run's darn writer, so the decision record's split of who ran which step is stated only for the orch's part."
    fix: "In docs/research/typescript-hub-trial.md, name the session that seeded the repository and ran the pre-push checks in the sentences at lines 40-43, and add one sentence after line 47 saying the session writing the report watched the ts run read-only and wrote the report and notes. Use the same plain wording as the existing orch sentence at line 47."
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:12
    summary: "The change description says no TypeScript tests ran on a farm because the hub was unpaired and the system Node is no toolchain a farm accepts. The report says the only cause seen at run time was `gate.farm.listen is empty`, and that the system-Node point was read from `internal/farmlisten/node.go`, not run."
    fix: "In _lym/landing/summary.md, reword the third gap bullet to say no TypeScript tests ran on a farm because the hub was not paired with one, and add that, by the code, the system Node would also be refused as a farm toolchain, which was read from the code rather than run."
  - id: F5
    severity: NIT
    class: consistency
    location: docs/research/typescript-hub-trial.md:47
    summary: "The orch also changed the ts hub's config mid-run, setting `beam.window_placement` to `same` at 07:51:46Z (`_bolt` commit 96c33c1). The report says only that the orch ran the clone, the config and the task start, so a reader cannot tell whether this was a hand step the run needed."
    fix: "In docs/research/typescript-hub-trial.md, add a clause after line 47 naming the mid-run `beam.window_placement: same` change and either why it was made or that it was a display choice the run did not need. Unverified: why the orch made it. The ts hub's event log records no reason."
---

### [LOW] A finding slug no longer resolves on the board

**Location:** `docs/research/typescript-hub-trial.md:80`

**Issue:** All eight slugs were filed as notes between 07:57:00Z and 07:57:15Z, before the commit at 07:57:37Z.
At 07:58:17Z the triage agent merged B10 `ts-tier-go-notices` into `tenting-read-fails-closed`, according to the loomyard hub's event log.
`board.json` now holds no entry with that slug.
At 08:00Z the orch turned `ts-worktree-no-node-modules` and `fresh-hub-reconcile-notice` into draft tasks.
A reader who follows the report's slug for the Go-notices finding finds nothing.
The other seven slugs resolve, and their bodies agree with the report.
`ts-worktree-no-node-modules` and `fresh-hub-reconcile-notice` were checked word by word against the report.

### [LOW] The fixer's red-then-green gate calls are missing from the table

**Location:** `docs/research/typescript-hub-trial.md:63`

**Issue:** The ts hub's gate run records hold five tier0 calls.
Three carry a gate key and a computed or whole scope: `darn-write` ran 5 tests, `code-burler-fix` ran 6, and `finalize` ran `src` with 9 of 9 passing.
The other two have `scope_form: targets` and no gate key.
The call at 08:53:15 failed with `orders equal counts of accented words…`, and the call at 08:53:25 passed 6 of 6.
The decision record asks for test reach and red-first as one area.
The report's Red-first row stops at "not exercised", which holds for lym's red-first check.
It still leaves out the one red-then-green run that happened.
The Test reach row counts only the gate-chosen calls.

### [LOW] Who seeded the repository and who watched the run is unstated

**Location:** `docs/research/typescript-hub-trial.md:40`

**Issue:** The Goal has the writer seed the repository, and the `Added after Discussion` ruling splits the steps.
Under that ruling, the orch ran clone, config and start, and the writer watched read-only, ran npm and vitest, and wrote the report and notes.
The report states the orch's share at line 47.
Lines 40-43 put the seeding and the pre-push checks in the passive voice.
Every "the writer" later in the report is the ts run's darn writer.
The darn writer's transcript, `af067a1f`, shows the `npx tsc --noEmit` call that downloaded `tsc@2.0.4`.
No sentence names the trial session's own part.

### [LOW] The change description gives two causes for no farm run where one was observed

**Location:** `_lym/landing/summary.md:12`

**Issue:** Every gate run record has placement `local` with cause `gate.farm.listen is empty`.
`internal/farmlisten/node.go` does refuse a node under `/usr` or `/usr/local`, and `node` on this machine is `/usr/bin/node` v22.22.1.
The report qualifies that second point as read from the code, not run, at line 92.
The change description states both points as the reason, without that qualifier.

### [NIT] The orch's mid-run config change is not mentioned

**Location:** `docs/research/typescript-hub-trial.md:47`

**Issue:** The ts hub's event log records `beam.window_placement absent → same in the default layer` by `ly:orch` at 07:51:46Z.
That was two and a half minutes into the run, after the setup config at 07:48.
The report's account of the orch's steps leaves it out, and gives no reason.

## Rejected

- Figures traced and found to match.
  The 3 tests before the push hold: `words.test.ts` has 2 and `count.test.ts` has 1.
  About six minutes holds: filed 07:49:13Z, landing commit 08:55:19 local.
  The landing gate ran 9 of 9 on `src`.
  The first build took 4.5 s with `added 52 packages`, and the later build logs are empty.
  Models per role match the run's usage records: `darn` and `code-burler-review` on Opus, `code-burler-fix` and `code-bouncer-judge` on Sonnet.
  There was one review round, F1 MEDIUM on code-unit tie order, which the fixer fixed with `localeCompare(…, "en")`.
  Teardown removed the `top-words` worktree.
  The prime's `.git/info/exclude` holds only lym's entries.
  `.gitignore` holds the four entries named.
- Claims about lym's code hold at HEAD.
  The red-first gate passes an entry without `gateslot.BugLabel` at once, per `internal/loomshed/redfirstgate.go`.
  `internal/driftengine/template.yaml` sets `enabled: false`.
  `gateslot.CommentLintExtensions` gives none to a row without Go extras.
  Every row but Go's has `formatter: none`.
  `internal/farmlisten/node.go` refuses system node roots.
  No TypeScript scribe skill exists.
  `language.rename_tools` is empty, and `docs/typescript-hub.md` says no rename tool ships.
  `internal/gateslot/template.yaml` sets `scoper: none`.
  The `-trimpath` and `started 0 test binaries` lines appear in each verify log.
- The preamble has the five fields and a valid status.
  Its commit `54b780b015` is the build the ts hub ran, and `by` matches this run's Sonnet darn writer.
  The index entry's outcome opens with `open`, and the new `languages` topic sits in alphabetical order between `glyph` and `loom`.
- Merge danger `two-way` with blast radius `docs` fits a docs-only diff.
- Line 27 of the report is 120 characters.
  The repository states no markdown line limit, and the rubric forbids inferring one, so it is not raised.
