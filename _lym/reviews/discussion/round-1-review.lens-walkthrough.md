```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran one concrete case through each decision's mechanism, D1 to D12, and checked the end state against the decision's stated purpose.

**List: each decision, the case used, purpose met or not**
- D1: an issue filed by selfreport with no comments, then the same issue after an outsider comments. Trusted, then untrusted. Met.
- D2: the operator's orch runs `lym board intake start` under `true` over every open issue. The record is written and the agent starts. Met, but the record lacks the field D5 needs (finding 2).
- D3: under `full`, one trusted issue #5 and one outsider issue #6. The agent starts over [5]. #5 is closed by its import, so the next interval does not list it again. #6 stays open. Met.
- D4: the report ends `done` and the dobby's next tick concludes it. Failed numbers are recorded, the `[dobby intake]` line is posted and the record is cleared. Met.
- D5 (case a): an intake-strand upsert of a split note naming listed issue #7, which is untrusted. The mark is set. Met.
- D5 (case b): an upsert from the same strand naming a trusted listed issue #8, with a body quoting #7. Not met (finding 1).
- D5 (case c): the guard checks the writing strand's name against the intake record. Not met (finding 2).
- D5 (case d): the agent folds an issue into an unheld task, as its outcome rules allow. Not met (finding 3).
- D6 (case a): first run under `full` with three bug notes on the board. All three are held, and a new intake note is listed `new`. Met.
- D6 (case b): `full` is switched to `true` for a day and back to `full`. Not met (finding 4).
- D7: two bug notes labelled `fabricengine` are listed. The orch merges, promotes and releases one darn `solid` task with `depends_on` set. Met.
- D8: a board upsert under the write section appends under the held lock, and `commitDirty` commits the board and event files together. Met. A diverged local commit that pruned lines replays by line id. Met.
- D9 (case a): a driver's row status write, `SetStatus("running · Plan-Write")`, enters the write section. Not met (finding 5).
- D9 (case b): `lym board upsert` with `why` writes one event. Met.
- D10: `lym report digest --since 8h` after a night with one landing and one severe halt. Grouped by entry. Met.
- D11: the hub settings row shows both keys under `full` and under `true`. Met.
- D12: the glossary `task` line is changed and board-policy names the exception. Met.

**Findings**

1. **BLOCKING · design · `decision-record.md` D5 (mark rule), and D1's rationale.**
   - In a verb-started intake, the listing holds both untrusted and trusted issues. D2 has the verb start over every open issue.
   - The agent reads every issue with `--full` and may write a new note naming a trusted listed issue while its body quotes an untrusted issue.
   - D5 sets `outsider_text` only when an issue named in the note's own `issues` is untrusted. That note lands unmarked, is labelled `bug`, enters D6's automatic triage, and D7 makes and releases a task from it.
   - This defeats D5's purpose that "no unmarked text lands", and D1's claim that no outsider text reaches automatic intake or triage.
   - Fix direction: mark every note a strand writes when its record's listing held an untrusted issue at write time.
   - Evidence: `decision-record.md:62-64` (the verb lists every issue), `:107` and `:118-119` (the mark is judged per named issue); `contracts/orchrole/role-intake.md` (the fork reads `--full` and writes split notes by upsert).

2. **MEDIUM · consistency · `decision-record.md` D2 (intake record) against D5 (guard).**
   - The intake record holds the strand GUID, start time, report path, starter and issue numbers, but no strand name.
   - D5's guard judges a board write by the writing strand's name. The board receives that name as `Config.StrandName`, from `agentname.StrandNameEnv`.
   - So the guard is handed a name and a record that names only a GUID. "Names that strand as live" also needs a liveness read the board engine has no stated way to make.
   - Evidence: `decision-record.md:59-60`, `:103`; `internal/boardengine/config.go:60-62`; `internal/slackcli/wiring.go:185`.

3. **MEDIUM · consistency · `decision-record.md` D5 refusal way forward against D2's "sends no message".**
   - D2 has the stencil carry `role-intake.md`'s fold rule unchanged, and that rule folds into any entry that is not run-held.
   - D5 refuses a fold into a task from the intake strand. Its way forward is "leaving the change to the agent's parent through creel".
   - D2 says the agent sends no message, so the refusal names a step the agent may not take. The issue is left neither folded nor noted.
   - The stencil needs its own rule for this case, such as "a refused fold becomes a new note", and the refusal should name it.
   - Evidence: `decision-record.md:66-68`, `:109`, `:111-112`; `contracts/orchrole/role-intake.md` (fold rule, run-held fallback).

4. **MEDIUM · design · `decision-record.md` D6 held set.**
   - The held set is filled only when the dobby has no seen set. Triage, including the seen-set update, runs only while the prime resolves `full`.
   - So bug notes filed while `full` is off are neither seen nor held. When `full` comes back, the first triage line lists the whole backlog as `new`, and each note comes due after `beam.triage_wait_h`, so the backlog turns into tasks.
   - The rationale says the held set prevents exactly this.
   - A related gap: the record does not say whether an empty seen set counts as "no seen set". After a first run with no bug notes, that reading holds every later note forever.
   - Evidence: `decision-record.md:135`, `:139-141`, `:153-154`.

5. **MEDIUM · consistency · `decision-record.md` D9 first bullet.**
   - D9 lists "status ... changes" as events and says "a run's row-by-row status write is no event". Both reach the board's write section as a status change.
   - The record names no rule the write section uses to tell them apart. A release (`set-status null`), a driver's row write, and `SetStatusPushed`'s landing done mark all look the same there.
   - The D9 acceptance test asserts "a run's row status write adds none". The fix names the discriminator, such as the status value's run-row form or the caller.
   - Evidence: `decision-record.md:206-208`, `:296-297`; `internal/boardengine/board.go` (`SetStatus` and `SetStatusPushed` both go through the write section).

**Tool calls**
- One grep over `internal/boardengine/intake.go`, the `StrandName:` sites and the `agentname` roles. My context lacked how the board receives a strand's name and how imports carry `issues`; I needed both to walk D5 against D2's record.

No throwaway repositories were created.
