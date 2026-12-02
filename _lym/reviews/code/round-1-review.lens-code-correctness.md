```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function the diff adds or changes on one concrete case, failure paths included.

**Functions and branches, with the case run**

- `githubclient.Login`, `user.GetLogin()==""`: returns an error. Correct.
- `hubissues.untrusted`: issue author equals the login and one comment author is `""`: untrusted. Correct.
- `hubissues.ReadIssue`, login read fails: error, no verdict. Correct.
- `hubissues.ReadIssue`, comment list fails: error. Correct.
- `hubissues.ReadOpenIssues`, issue with `Comments==0`: no comment fetch, judged on the author only. Correct, since the count and the text come from the same read.
- `boardengine.checkIntakeStrand`, `intakeListing` nil: passes. Correct.
- Same, reader errors: refused with a retry. Correct.
- Same, `found=false` or another agent name: refused with the strand's end. Correct.
- Same, rename: `renamedFrom` is set, so refused. Correct.
- Same, an import of issue 9 outside the listing: refused. Correct.
- Same, `importedIssue==0`: the listing check is skipped. Correct.
- Same, removal or merge: the `before` leftover catches it. Correct.
- Same, an existing entry with no change: skipped and not marked. Correct.
- `judgeIntakeAdd`, task kind: refused naming a note. Correct.
- Same, note with empty `issues`: refused. Correct.
- Same, note with issues {1, 9}: refused. Correct.
- Same, note with `status`, `run_settings` or `depends_on`: refused. Correct.
- Same, note with `project`, `front`, `lane`, `recipe`, `priority`, `order` or `discussed`: passes. This is finding 2.
- `judgeIntakeChange`, note promoted to task: refused naming a note. Correct.
- Same, type label added to a note or a task: refused first. Correct.
- Same, one label swapped for another: the length check refuses it. Correct.
- Same, fold of issue 3 into a note holding [5]: `foldIssue` appends, so [5,3] equals `append(prior,3)` and the fold passes. Correct.
- Same, fold into a task: refused naming an import as a new note. Correct.
- Same, `foldIssue` with a type label on the issue: dropped for a note target, so the guard is not tripped. Correct.
- Same, body edit on a note with no import: refused. Correct.
- `changedFields`: excludes `outsider_text` only. Correct.
- `Store.importIssue` with `Untrusted`, new note and fold alike: the entry is marked. Correct.
- Same, issue already recorded: returns before marking, and `noWrite` skips the guard. Correct.
- `Store.MergeTasks`, a marked removed entry merged into a new slug: the mark is computed before the removal and set on the kept entry. Correct.
- `replayFields` sticky `Set`, commit false→true with origin false: true. Correct.
- Same, origin true and commit unchanged: the field is not in `Changed`, so it is kept. Correct.
- `replayRun.addEntry`, add clash where only `outsider_text` differs: no loss, and the origin entry is marked through the store index. Correct.
- `intakeagent.Start`, empty listing: refused. Correct.
- Same, record names a live strand: refused with no write. Correct.
- Same, record names a dead strand: replaced. Correct.
- Same, `StrandLive` errors: refused with no write. Correct.
- Same, `shuttle.Start` fails: `started` is the zero value, so no write and no stop. Correct.
- Same, launch succeeds but the write fails: the strand is stopped and the error returned. Correct.
- `intakeagent.RecordVerdicts`, record missing: `ErrNotNamed` and no write. Correct.
- Same, {1:true, 9:true}: 9 is ignored. Correct.
- Same, {1:false} after 1 was set true: stays true. Correct.
- `intakeagent.takeRecord`, no lock directory: `ErrNotExist`, so `false`. Correct.
- Same, file absent: `false`. Correct.
- `intakeagent.Conclude`, empty report: `Split` gives [""], so `Done` is false. Correct.
- Same, report read fails with an error other than not-exist: the record is already removed and the strand stopped, and an error is returned. This is finding 3.
- `intakeagent.Deadline`, 5 min waited: start plus 35 min. Correct.
- `boardcli.intakeCaller.record`, read error: refused with a retry. Correct.
- Same, record names another strand: refused with the strand's end. Correct.
- `boardcli.recordVerdicts`, write fails: refused with a retry, and no text is printed. Correct.
- `boardcli.strandListing`, a listed issue now closed: no verdict, not printed. Correct.
- Same, a listed but recorded issue: verdict written, not printed. Correct.
- `boardcli.intakeList`, strand with an unwritable record: refusal only, no issue text. Correct.
- `boardcli.intakeList`, operator: unchanged filtering. Correct.
- `boardcli.intakeImport`, strand with an unlisted issue: refused before any GitHub read. Correct.
- Same, `ReadIssue` answers 404 or token unresolvable: wrapped as "was not read … way forward: retry the import". This is finding 1.
- `boardcli.intakeClose`, strand with an unlisted issue: refused. Correct.
- `boardcli.intakeStart`, prime owned elsewhere: refused before any GitHub read, naming the machine and its orch. Correct.
- Same, no unrecorded issue: `{"issues":[]}` and nothing starts. Correct.
- Same, no shortname: falls back to a bare `orch` address. Correct.
- `boardcli.readIntakeListing`, record not found: `false, nil`. Correct.
- `boardcli` `PersistentPreRunE`, intake strand under `--board-path`: every write is refused naming a hub worktree. Correct.

**Findings**

1. LOW · design · `internal/boardcli/intake.go` (the `intakeImport` `ReadIssue` error branch)
   Every `ReadIssue` failure is wrapped with "way forward: retry the import". That includes failures a retry cannot fix: a missing issue (404), an unresolvable token, or an unread login. Those errors already carry their own text, so the wrapper gives a wrong way forward, and sometimes a second one.
   Evidence: the diff at `006-internal-boardcli-part1.diff:368-371`. `hubissues.ReadIssue` returns the `TokenLogin`, `GetIssue` and `ListIssueComments` errors unchanged (`010-internal-hubissues.diff:76-89`).
   Fix: keep the "nothing is written" wrapper but name a retry only for a transient failure. Otherwise pass the classified error's own way forward through.

2. LOW · design · `internal/boardengine/intakeguard.go`, `judgeIntakeAdd`
   A new note from the intake strand is refused only for `status`, `run_settings` or `depends_on`. A note that names a listed issue but also sets `project`, `front`, `lane`, `order`, `recipe`, `priority` or `discussed` passes. So the strand can put a fresh note into a beam's membership or ordering, which D5's "every other change is refused" does not allow.
   Evidence: `008-internal-boardengine.diff:285-287`, and the upsert keys in `store.go` `UpsertPayloadKeys` (`008-internal-boardengine.diff:658`).
   Fix: refuse a new note carrying any field beyond `slug`, `title`, `brief`, `body`, `kind`, `labels` and `issues`, with the four-outcomes way forward.

3. LOW · design · `internal/intakeagent/agent.go`, `Conclude`
   When the report exists but fails to read, `Conclude` has already removed the record and stopped the strand before it returns the error. A caller that retries finds no record, so the report path is lost to the conclusion.
   Evidence: `011-internal-intakeagent.diff:233-246`.
   Fix: read the report before `takeRecord` removes the record, or keep the record when the report read fails with an error other than not-exist.

**Tool calls**
- Read `internal/boardengine/intake.go` lines 100–260 and `replay.go` `originEntry`: `importIssue`'s order, the mark placement and the add-clash index were not in my context.
- Read `foldIssue` in `internal/boardengine/intake.go`: needed how a fold orders issues and drops type labels, to check the guard's fold equality.

I created no throwaway repositories.
