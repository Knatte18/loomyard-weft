The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/dobbyengine/loop.go:170: wrapped break: // AdmitStart asks the account capability to admit and reserve one session for the run of the task slug,
internal/shuttleengine/accountkeeper.go:11: wrapped break: // It refuses the told worktree's account setting when it resolves to no account this machine can run a session on,
internal/shuttleengine/accountkeeper.go:15: line length: // ReserveAccount admits and reserves one session of kind and model for the first launch of a run in the told task worktree.
internal/shuttleengine/accountkeeper.go:19: wrapped break: // The admission and the reservation happen under one hold of the machine's session ledger lock,
internal/shuttleengine/claudeengine/accountenv.go:107: line length: // Any other launch resolves as a fresh one: a record on `default` or on a number the registry no longer holds counts as none.
internal/shuttleengine/claudeengine/accountkeeper_test.go:1: line length: // accountkeeper_test.go tests the Claude engine's check of a new worktree's account setting and the drop of a removed worktree's row.
internal/shuttleengine/claudeengine/accountreserve_test.go:37: line length: // TestClaude_ReserveAccount pins the admission of a reservation: the account it takes, what it writes and when it refuses.
internal/shuttleengine/claudeengine/accountrow.go:149: wrapped break: // auto takes the reserved account when reserved names one of the accounts the hub's letters map to that holds a login
internal/shuttleengine/claudeengine/accountrow.go:177: line length: // It is usable when the number is one of the accounts the hub's letters map to, holds a login and no usage limit blocks it.
internal/shuttleengine/claudeengine/accountswitch.go:29: wrapped break: // The candidates are the accounts the hub's letters map to, except the launched one,
internal/shuttleengine/claudeengine/accountswitch.go:32: wrapped break: // It rewrites the run directory's record to that account, so a resume of the run stays on it,
internal/shuttleengine/claudeengine/claudeengine.go:169: line length: // A fresh launch takes the reservation the worktree holds and runs on its account while the setting is auto and it is usable;
internal/shuttleengine/claudeengine/doc.go:117: line length: // Only a launch, a resume that resolves its account afresh, SetAccount and the usage-limit switch write a row or run a pick;
internal/shuttleengine/claudeengine/doc.go:128: wrapped break: // CheckAccount, ReserveAccount, HeldAccount and DropAccount implement shuttleengine.AccountKeeper,
internal/shuttleengine/claudeengine/doc.go:130: wrapped break: // CheckAccount refuses a worktree being made or taken over whose setting resolves to no account this machine can run on,
internal/shuttleengine/claudeengine/doc.go:161: line length: // It moves a run only when the worktree's setting resolves to `auto`, read under the pin of its row, not by the row's value.
internal/shuttleengine/claudeengine/doc.go:213: line length: // A reservation names the hub and the worktree it is for, and a new one replaces the worktree's earlier one no launch took.
internal/shuttleengine/claudeengine/doc.go:345: wrapped break: // It copies the session's newest transcript into the directory of the account that run directory's record names,
internal/shuttleengine/claudeengine/resume.go:39: wrapped break: // Otherwise an engine told a hub board directory and a worktree resolves the account afresh, as a launch would,
internal/shuttleengine/claudeengine/resume.go:42: line length: // An empty runDir decides nothing: the directory is the one the worktree's next launch settles its row to, without writing.
internal/shuttleengine/claudeengine/resume_test.go:343: line length: // A record naming a registered number decides, though a fresh pick would take account 1, which account 2's use ranks last.
internal/shuttleengine/claudeengine/resume_test.go:344: line length: // A record naming `default` or a number the registry lacks resolves afresh, is rewritten and carries the transcript there.
internal/shuttleengine/doc.go:130: line length: // Its ResumeRunDir names the run directory whose record holds the account the session ran under, and the resume stays on it.
internal/shuttleengine/engine.go:367: line length: // runDir is the run directory whose record names the account the session ran under, empty when no run of this machine recorded it.
internal/shuttleengine/engine.go:382: line length: // runDir is the run directory whose record names the account the session ran under, empty when no run of this machine recorded it.
