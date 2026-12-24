```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set review (lens code-affected-set) of commit 97e6272e.

**Set per change**
1. `Board.SetStatus`, now lym's own write.
   - Callers: `pairteardown/claim.go:189`, `battencli/cancelcmd.go:407`, `fronttask/hub.go:48`, `beamcli/deps.go:319`, `retrocli/cli.go:172`, `reviewtask/file.go:108`. All are internal and all release or end a run. Covered.
2. `checkRunDrafts` on user writes.
   - `set-status`, upsert, batch and merge are covered.
   - The view's draft requires an empty status first (`hubview/boardwrite.go:405-411`) and goes through `SetStatusReleasingProject`. Covered.
   - `MakeSketch`, `EndBeam`, `EndRaddleEntry` and `ReleaseRaddleParts` never set draft over a run status. Covered.
3. `SetRunStatus` through `writeRunStatus`.
   - The loom, pawl, raddle and batten callers behave as before. `sketchFinish`'s draft (`loomcli/wiring.go:248`) still passes. Covered.
4. `RunDraftError` matching `ErrRunLocked`.
   - No production code outside `boardengine` matches `ErrRunLocked`. Covered.
5. The refusal text naming `lym tender pause`.
   - The verb it names refuses a slug with no pair. Not covered, finding 1.
6. The claim now comes before the status file.
   - Readers of "run status, no status file" are the dobby's start selection and run listing. Not covered, finding 2.
7. A draft refusal reported as `KindBusy`.
   - `armrules.go`, `decideDrive` and the driver stencil (`shed-template-driver.md:84`) fit. The kind's own doc is not covered, finding 3.
8. Function move to `seedstatus.go`, and the length ratchet.
   - `arm.go` is 1024 lines and the ratchet says 1024. Callers are unchanged. Covered.
9. Docs and rule documents.
   - `docs/overview.md`, the batten package doc and the `set-status` help are updated.
   - The orch role texts, board skill, specs and README describe only the release, so nothing there goes stale.
   - The `doc.go` run-lock section is updated, but its order now misleads, finding 4.
   - No PATTERN entry states the old behaviour, and no PATTERN change or stencil change is declared or made.
10. Tests.
    - The existing cancel, teardown and front-task tests that expect a draft go through own writes. No fixture drafts a run-held entry as a user. Covered by reading; I ran none.
11. Commit message.
    - The `Root-Cause:` trailer is present and names the defect the diff removes. There is no departure or loosened check to explain.

**Findings**

1. MEDIUM, design. `internal/boardengine/runlock.go:166-171`
   - Summary: the first way forward the draft refusal names, `lym tender pause <slug> --hold`, is itself refused from the claim until the pair exists.
   - Evidence: `internal/tendercli/cli.go:284-295` answers `pause: "<slug>" has no pair in this hub; way forward: name one of the pairs`. The new claim is written before Worktree-Create makes the pair (`seedstatus.go:77-91`).
   - That gap is the window the board entry is about. It also lasts as long as a run halted at Worktree-Create has no pair.
   - The cancel it names accepts a run status alone (`cancel.go:813`), so one way forward remains.
   - Fix: make the text say the pause works once the pair exists and name the cancel for before that, or let the pause take a claimed run without a pair.

2. MEDIUM, design. `internal/battencli/seedstatus.go:66-74`
   - Summary: a start that claims the entry and then fails to write its status file, or dies between the two, leaves an entry the dobby neither starts nor lists.
   - Evidence: the claim runs inside the mutate closure, before `state.UpdateJSON` writes the file. `released` requires an empty status (`dobbyengine/starts.go:98-100`), so the recorded backoff never leads to a retry. `dobbyRunViews` builds its views from `run.status` of batten's runs (`dobbyreads.go:368-388`); I did not open `battenRunsWhere` to confirm that it skips a run without a status file.
   - Before the diff, the entry kept its empty status on such a failure and the dobby retried it.
   - A failed write posts one refused-start notice; a killed process posts none. A hand-run `lym batten run <slug>` recovers it, since the start guard refuses only a draft.
   - Fix: undo the claim when the status write fails, and let a start or the dobby recognise a `starting · Worktree-Create` entry with no status file as startable.

3. LOW, consistency. `internal/shedverbs/step.go:29-31`
   - Summary: `KindBusy`'s doc lists its causes as "held elsewhere or no longer seeded", and a start refused because its entry is a draft now reports this kind too.
   - Evidence: `internal/battencli/arm.go:812-813` states the new cause, and `armrules.go:161-162` maps it.
   - Fix: add "or not released" to the `KindBusy` comment.

4. NIT, consistency. `internal/boardengine/doc.go:360-368`
   - Summary: the inserted `*RunDraftError` lines separate the scope refusal from its sentence "The refusal is a *RunLockedError…". That sentence now follows a paragraph about another refusal and reads as contradicting it.
   - Fix: name the scope refusal in that sentence, or move the draft lines below it.

**Tool calls (5)**
1. Grep of `contracts`, `plugins`, `pattern`, README and docs for draft and claim wording: my context held only `docs` and some Go packages.
2. Grep of tests that draft an entry, plus the create-flow test's claim assertion: the fixtures were not in my context.
3. Grep of board, view and batten help and package docs for run-lock and draft text: only the changed lines were in my context.
4. `dobbyreads.go:360-470` and `dobbytriage.go`: the dobby's run listing was missing from my context.
5. The driver stencil's `busy` disposition and the orch texts naming `tender pause`: neither was in my context.

I created no throwaway repository.
