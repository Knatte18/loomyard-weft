```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the amended board entry's goal points and the record's `Added after Discussion` entries.

**Per change: the decision it traces to**

| Change | Traces to |
|---|---|
| `internal/githubclient`: `Login` and its doc lines | D1 reads (GET /user token login) |
| `internal/hubissues`: `Author` on issue and comment, `TokenLogin`, `ReadIssue`, `ReadOpenIssues`, `untrusted`, doc and tests | D1 reads (author logins, trust verdict from a fresh read, an unnamed author is untrusted) |
| `internal/intakeagent` (new): `agent.go`, `record.go`, `doc.go`, tests, `testmain_test.go` | D2 (record under lock, start through shuttle as role `intake`, 30-minute `Timeout` with `Deadline` adding usage-limit waits, parent, `Conclude`, `RecordVerdicts`) and the Exports line |
| `internal/lymdirs`: `IntakeRecordName`, `IntakeReportDirName` | D2 (record named in `lymdirs`) |
| `internal/agentconfig`: `RoleIntake`, its `template.yaml` skills row | D2 (agentconfig role entry) |
| `contracts/stencils/beam/beam-template-intake.md`, plus its registration and `roleOpeningStencils` row in `stencils.go` | D2 (stencil); the registration is forced by the stencil |
| `contracts/orchrole/role-intake.md` rewrite | D2 (keep only the orch's part) |
| `internal/boardcli/intakestart.go`: `intakeStart`, `refuseOffPrimeOwner`, `resolveIntakeModel`, `intakeShuttle` | D2 (`lym board intake start` with its owner-machine refusal; the live-strand refusal comes from `intakeagent.Start`) |
| `internal/boardcli`: `intakeCaller`, `strandListing`, the listing checks in list, import and close, `recordVerdicts`, the `IntakeListing` wiring in `cli.go`, doc lines | D5 (strand reads write verdicts first; list, import and close bounded to the listing) |
| `internal/boardcli/intake.go`: import through `ReadIssue` with `req.Untrusted` for every caller, and the retry refusal on a failed read | D5 (import by any caller marks from the same read; a failed trust read refuses) |
| `unrecordedOpenIssues` refactor | Forced by the strand/non-strand split of `intakeList` |
| `internal/boardengine/intakeguard.go`, the `board.go` hook, `Config.IntakeListing`, doc section, `intakeguard_test.go` | D5 (the guard and its ways forward) |
| `internal/boardengine`: `Task.OutsiderText`, the mark in `importIssue`, the merge mark through `anyOutsiderText`, the sticky `replayFields` row, `addEntry`'s carry onto origin, `UpsertPayloadKeys` comment, replay test row | D5 (`outsider_text`) |
| `internal/shuttleparity/producers_test.go`: `buildIntakeAgent` row | Forced: `PATTERN-engine-parity` says a new producer takes a producer-table entry |
| `docs/overview.md`: the `hubissues` line, the new `intakeagent` line and the intake paragraph | Forced: the overview's package tree and the intake prose go stale without them |
| `pattern/PATTERN-lym-files.md`: the `beam/intake.json` cache bullet | Forced: the background file enumerates the `.lym` caches |
| Test signature updates in `intake_test.go` | Forced by the new `intakeCaller` parameter |

No change traces to nothing, and no commit carries a `Pattern-Departure:` trailer.

**Per decision: the changes that build it**

| Decision | Built by |
|---|---|
| D1 reads | the githubclient and hubissues changes; built whole |
| D2 | the intakeagent, lymdirs, agentconfig, stencil, role-intake, intakestart and parity changes; built, apart from finding 2 |
| D5 | the boardengine guard and mark, and the boardcli strand verbs; built, apart from finding 1 |
| Exports | `ReadRecord`, `Start(StartRequest{Issues, Starter})`, `Conclude`, `IssueRead.Untrusted`, `Task.OutsiderText`; all built |
| Added after Discussion F21 (D6 held set) | none. It amends D6, which this part's Delivers line does not claim, so no finding |
| Added after Discussion F22 (D9 replay losses) | none. It amends D9, also outside this part's Delivers, so no finding |

**Findings**

1. **BLOCKING · design · `internal/retrocli/cli.go:245-253`.** D5 says that from an intake-role strand "the board refuses every write unless the intake record names that strand", and lists task creation and release among the refused changes. The diff wires `Config.IntakeListing` only into `boardcli`'s `PersistentPreRunE` (`internal/boardcli/cli.go`, the `isIntakeStrand` block). `retrocli.openBoard` sets `cfg.StrandName` "so the board's guard judges a new task as it does on `lym board`", but it gets no `IntakeListing`. As a result, `lym retro` run from the intake strand upserts and releases a task (`internal/retrocli/cli.go:163,167`) that neither `checkTaskCreation` (the name `ly:intake` has no slug) nor `checkIntakeStrand` (its listing reader is nil) refuses. That is the exact hole D5's rationale names. Evidence: `internal/retrocli/cli.go:243-253`, `:159-167`; `internal/boardengine/intakeguard.go:59-61`.

2. **LOW · scope · `internal/boardcli/intakestart.go:697-704`.** D2 says `lym board intake start` "starts the agent over every open issue". `intakeStart` drops every open issue some entry already records. One such issue is left open by an import whose close failed, and no later agent ever gets it to retry the close. The change description and `role-intake.md` state the narrower rule ("every open issue no entry records"), so the diff departs from the entry's wording without a recorded correction. Evidence: `intakestart.go:697-704`; decision record D2, line 36.

Tool calls: none. Every fact above was already in the inherited context. I created no throwaway repositories.
