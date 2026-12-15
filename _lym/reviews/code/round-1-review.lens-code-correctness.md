```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. I ran concrete cases through each changed function and branch.

**Cases run**

| Function / branch | Case run | Result |
|---|---|---|
| `strandListing` | trusted #1, untrusted #2, unlisted #3; #1 seen untrusted earlier; issue already recorded; GitHub read fails; record write fails | correct: no text returned before verdicts are written |
| `intakeList` | strand with nothing to list; strand error with nil `waiting`; operator path | correct: `issues` is `[]`, errors return before the output |
| `intakeImport` | `vetted` null, true and absent; trusted and untrusted issue; strand and operator | correct for a fresh issue; see F1, F2, F4 for other states |
| `checkListed` | unlisted, untrusted and trusted issue; record gone | refuses correctly; see F2 for an issue the board already records |
| `issueToClose` / `intakeClose` | operator; strand with a late outsider comment; read failure; verdict write failure; tent | correct: no GitHub mutation on any refusal |
| `intakeStart` | no issues; only untrusted; mixed | correct: no agent starts when all wait |
| `Board.ImportIssue`, vetting check | `""`, orch, intake strand, other run agent; trusted issue with `vetted` | the session check holds; see F4 for its text on a trusted issue |
| `Store.importIssue` | pull request, recorded, closed, untrusted, untrusted and vetted | order is right; see F1 |
| `checkIntakeStrand` / `judgeIntakeAdd` | `importedIssue` 0; unlisted; untrusted; note naming #1 and #2 | correct |
| `changedFields` | entry that differs only in the mark | correct |
| `Record.Waiting` | empty listing; mixed listing | correct against the record; see F2 for stale entries |
| `listIntake` | empty; only waiting; only already named; trusted and new waiting; failed issue turned untrusted; verdict back to trusted; `List` error; state write error; agent start error | correct except F3 |
| `reportWaiting` | nil; post fails; state write fails after the post | correct: retried at the next listing |
| `concludeIntake` | done; not done; post fails; state write fails | correct ordering; see F2 |
| `readIntakeOutcomes`, `waiting` | `#2 waiting`; trusted `#1 waiting` | first correct; second dropped without a word, see F4 |
| `intakeLine`, `waitingClause`, `issueRefs`, `appendNew` | nil and populated | correct |

**Findings**

**F1. MEDIUM, design.** `internal/boardengine/intake.go:149`, `importIssue`
- **Summary:** a vetted import has no effect on an entry that already carries `outsider_text`, so that entry stays out of triage.
- **Case, recorded issue:** #462 is recorded by a marked note. The operator runs `import {"issue":462,"slug":"x","vetted":true}`. The recorded check returns `Recorded` first, and the verb prints success. The mark stays.
- **Case, fold:** a vetted import `into` a marked note also leaves the mark on.
- **Evidence:** `internal/boardengine/intake.go:149-151`; `internal/boardengine/task.go:96-100` ("no write clears it"); `internal/dobbyengine/triage.go:109` and `:385` skip the entry.
- **Conflict with the goal:** the board should hold no entry that triage silently skips, and a vetted issue should be a note triage covers.

**F2. LOW, design.** `internal/dobbyengine/intake.go:138` and `:378`
- **Summary:** the conclusion line can say an issue is waiting and "off the board" when it is already on the board.
- **Case, vetted during the run:** `intake start` prints `waiting:[2]` while the agent runs on #1. The operator vets #2 and the orch imports it. The agent then concludes, and `record.Waiting()` still holds #2, because a verdict is never cleared and the board's recorded issues are not consulted.
- **Case, close failed:** the strand imports #1 and its close fails. An outsider then comments, and a later `list` records the verdict. The line names #1 as both filed and waiting. The close retry is refused with "stays open and off the board", which is false.
- **Evidence:** `internal/intakeagent/record.go:62-70`, `:99-101`; `internal/boardcli/intake.go:373`; `internal/boardcli/intakestart.go:97`.
- **Effect:** the orch gets a wrong report. `State.Intake.Waiting` corrects itself at the next listing.

**F3. LOW, design.** `internal/dobbyengine/intake.go:225`
- **Summary:** when the listing mixes trusted and waiting issues and the agent fails to start, the waiting issues are not reported to anyone.
- **Case:** #1 trusted, #2 untrusted, and `startIntake` fails (stencil read, shuttle start or nearest-orch read). The code logs the failure and returns. No line names #2, and this repeats each interval for as long as the start fails.
- **Evidence:** `internal/dobbyengine/intake.go:221-228`; `reportWaiting` is called only when no trusted issue is listed.

**F4. LOW, design.** `internal/boardengine/intake.go:110`
- **Summary:** a strand that passes `"vetted":true` for a trusted issue is told to leave it open and report it `waiting`, and that report is then dropped.
- **Case:** the strand imports trusted #1 with `vetted`. The session check refuses before `req.Untrusted` is considered. The agent writes `#1 waiting`. `readIntakeOutcomes` passes it over, and the record holds #1 as trusted, so the line shows no outcome for #1.
- **Evidence:** `internal/boardengine/intake.go:110-113`; `internal/dobbyengine/intake.go:346-347`.
- **Bound:** under full autonomy the next listing takes #1 again; below full nothing does.

**Tool calls**
1. Searched `internal/boardcli` and `internal/boardengine` for where the session name is set, and read `state.UpdateJSON`. My context lacked the wiring behind `isOperatorOrOrchSession`.
2. Read `internal/boardcli/cli.go:165-212`. The first search missed the assignment, which is `cfg.StrandName, cfg.SandboxOwnerRun = sessionOf(location)`.

No throwaway repository was created.
