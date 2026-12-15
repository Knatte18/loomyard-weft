# Keep outsider issues off the board until the operator vets them

Intake used to import an issue that an account other than the hub's own wrote to as a note marked `outsider_text`.
Triage, the sweep and tidy skip such a note, so it sat on the board with no run and no line saying why.
Intake now stops that issue before the board:
it stays open on GitHub, nothing of it is imported, and it is reported as waiting for the operator's vetting.
Once the operator vets it, it is imported as an ordinary note that triage covers.
The board no longer gains an entry that triage silently skips for outsider text.

## What changes

- `boardengine`: `ImportIssue` refuses an issue whose read saw an outsider's text, with `WaitsForVetting`, unless `ImportRequest.Vetted` is set.
  Only the operator's or an orch's session may set `Vetted`; any other session is refused.
  No import sets `outsider_text` any more.
  An entry an older build marked keeps its mark, and a merge or a recurring filing still carries it over.
  The intake strand guard refuses an import, a fold, or a new note that names an issue its listing records as untrusted.
- `boardcli`:
  - `intake import` takes `"vetted":true`.
  - From the intake agent's strand, `intake list` prints only the number of an untrusted issue, under `waiting`, and never its text.
    `intake close` refuses such an issue, and `issueToClose` reads the issue afresh so a comment added since the listing is caught.
  - `intake start` prints a `waiting` list beside `issues`.
    It starts no agent when only waiting issues are open.
- `dobbyengine`: the `[dobby intake]` line names the waiting issues, whether the agent concluded or the listing found only waiting issues.
  The line for a listing with no trusted issue is posted by the dobby itself, with no agent.
  `State.Intake.Waiting` records the issues a line has named, so each is named once until a listing no longer shows it open and untrusted.
  A report line `#N waiting` is passed over when the report is read.
  The new `IntakeDeps.RecordedIssues` lets the line leave out an issue the board recorded before the agent concluded.
- The intake agent's template tells it to leave a waiting issue open, import, file and close nothing from it, and report the line as the number and `waiting`.
- A new `vet-issue` autonomy row, with the operator deciding at every level, gives the vetting to the operator.
  `contracts/orchrole/role-intake.md` tells the orch to report a waiting issue to the operator, never to vet it, and to import it with `"vetted":true` on the operator's word.
  `orch-role.md` and the autonomy `[dobby intake]` text point at it.
- `docs/overview.md`, the board skill and the package docs follow the new behaviour.

## Design decisions

- Refusing at the board, not only in the agent's prompt, keeps an outsider's text off the board even when the agent is steered.
  The strand guard, `import` and `close` all refuse an untrusted issue.
- The verdict still comes from the same read that fetched the text, so an import cannot pair a trusted verdict with newer text.
- The operator's vetting is a payload flag the operator or an orch passes.
  The board cannot tell the operator's word from an orch relaying it, so it trusts the session kind alone.
- Vetting should bind to what the operator read:
  the import payload should carry the number of comments the operator vetted,
  and `intakeImport` should refuse when the fresh read's comment count differs, naming the new comments.
  An edited body or an edited old comment would stay unseen, as a known gap.
  This binding is required but not in this diff, so a vetted import today carries the issue as its own fresh read finds it.
- An entry an older build marked `outsider_text` keeps its mark, and triage still skips it, with no clearing path.
  The hub's board holds no marked note, and a clearing path would fight the replay's sticky merge for no live case.

## To check by hand

- A comment added after the operator vetted an issue still imports with it, since the comment-count binding above is not delivered.
  Add the binding before merging, or confirm the gap is accepted.
- The listing path of the dobby's intake step with only waiting issues, and the failed-start path that still posts the waiting line,
  have unit coverage but were not run against a live GitHub repository and orch.
  Run `lym board intake start` over an issue a second account commented on, and check the `[dobby intake]` line and that the issue stays open.
- Run `lym board intake import '{"issue":<n>,"slug":"<slug>","vetted":true}'` for that issue, and check that it becomes an unmarked note and closes.

## Merge danger

**Door:** two-way
**Blast radius:** intake
