The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/boardcli/cli.go:6: wrapped break: // The intake group (list, import, close, start) comes from intakeCommand in intake.go,
internal/boardcli/doc.go:85: wrapped break: // `intake import` judges the issue's authors from the same read that fetched its text and passes the verdict to the board,
internal/boardcli/doc.go:85: line length: // `intake import` judges the issue's authors from the same read that fetched its text and passes the verdict to the board,
internal/boardcli/doc.go:87: wrapped break: // `intake start` starts the intake agent through `internal/intakeagent` over every open issue no entry records,
internal/boardcli/intake.go:5: line length: // Every GitHub read runs before the board write and passes its trust verdict in, so no write waits on GitHub under the board lock.
internal/boardcli/intake.go:325: line length: // strandListing reads the open issues of the intake strand's listing that no entry in recorded records, with their comments.
internal/boardcli/intake_test.go:32: line length: // fakeLogin is the login of the account the fake inbox's token belongs to, the author of every issue and comment by default.
internal/boardcli/intakestart.go:2: line length: // where the intake agent's files lie under the prime, the session an intake verb runs for, and the shuttle the agent runs through.
internal/boardcli/intakestrand_test.go:2: line length: // the listing they are bounded to, the trust verdicts each read writes into the intake record, and the mark an import sets.
internal/boardcli/intakestrand_test.go:43: wrapped break: // newIntakeStrand starts the intake agent's record over issues, all trusted at the start,
internal/boardcli/intakestrand_test.go:88: wrapped break: // it prints only the listed issues and records each one's verdict,
internal/boardengine/board.go:91: wrapped break: // It refuses an intake strand's net change its listing does not allow,
internal/boardengine/doc.go:318: wrapped break: // While the record names the strand, three changes pass: a new note naming only issues of the listing,
internal/boardengine/intakeguard.go:1: wrapped break: // intakeguard.go bounds the board writes of the intake agent's strand to its listing's four outcomes,
internal/boardengine/intakeguard.go:48: wrapped break: // checkIntakeStrand refuses a net change from the intake strand that its listing does not allow,
internal/boardengine/intakeguard.go:51: wrapped break: // The strand passes only while the record names it, and then only with a new note naming issues of its listing,
internal/boardengine/intakeguard.go:52: line length: // a label-only change that adds module labels to a note, or an import of an issue of its listing as a new note or a fold into a note.
internal/boardengine/intakeguard.go:53: wrapped break: // importedIssue is the issue the write imports, 0 for a write that imports none,
internal/boardengine/intakeguard.go:133: wrapped break: // judgeIntakeChange refuses a change the intake strand makes to an existing entry,
internal/boardengine/intakeguard.go:178: wrapped break: // changedFields returns the names of the fields a replay merges whose values differ between prior and task,
internal/boardengine/intakeguard_test.go:19: wrapped break: // newGuardedBoard seeds a board with a task, a note and a draft task as the operator,
internal/boardengine/intakeguard_test.go:47: line length: // TestIntakeStrandGuard pins which writes the intake strand may make while its record names it, and that it makes none after.
internal/boardengine/intakeguard_test.go:136: wrapped break: // on an untrusted import by any caller, on every entry an intake strand writes while its listing holds an untrusted issue,
internal/boardengine/intakeguard_test.go:136: line length: // on an untrusted import by any caller, on every entry an intake strand writes while its listing holds an untrusted issue,
internal/boardengine/replay.go:658: wrapped break: // Where origin holds one, each field commit's entry carries differently is reported lost,
internal/hubissues/doc.go:10: wrapped break: // An issue is untrusted when the issue or a comment has an author other than the token's own login,
internal/hubissues/doc.go:12: line length: // Intake marks the board text it writes from an untrusted issue, so the verdict always comes from the read that fetched the text.
internal/hubissues/hubissues.go:172: line length: // ReadIssue reads the issue numbered number and all its comments fresh, and judges their authors against the token's login.
internal/hubissues/hubissues.go:190: line length: // ReadOpenIssues reads every open issue with its comments fresh, each judged against the token's login, pull requests excluded.
internal/intakeagent/agent.go:1: line length: // agent.go starts and concludes the intake agent through shuttle: its prompt, launch spec, start, deadline and conclusion.
internal/intakeagent/agent.go:82: line length: // It refuses while the standing record names a strand that is still live, naming it; a record whose strand is gone is replaced.
internal/intakeagent/agent.go:185: line length: // Its skills come from agents.yaml under the intake role, and its segment is the coordinator's, since it acts for the hub.
internal/intakeagent/agent.go:219: line length: // Conclude ends the intake agent the record at recordPath names: it clears the record, stops the strand and reads the report.
internal/intakeagent/agent_test.go:77: line length: // TestStart_LaunchesTheAgentAndRecordsIt pins the launch spec, the prompt's outcomes and done line, and the record written.
internal/intakeagent/agent_test.go:152: wrapped break: // TestRecordVerdicts_SetsAndKeepsUntrusted pins that a verdict write sets a listed issue untrusted and never clears it,
internal/intakeagent/doc.go:15: line length: // and every read the strand makes writes its verdicts into it through RecordVerdicts before any issue text reaches the strand.
internal/intakeagent/record.go:1: line length: // record.go holds the intake record: the strand the intake agent runs in and the issues it works, with their trust verdicts.
