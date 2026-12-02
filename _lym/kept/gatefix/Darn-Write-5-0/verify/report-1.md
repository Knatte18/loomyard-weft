The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/lymdirs/dirs.go:3: line length: // the subdirectories under a worktree's `.lym`, under a hub's `.lym` and under the per-user lym state directory are declared here too.
internal/lymdirs/dirs.go:61: line length: // It sits under the machine-wide Claude account directory, and under a hub's Claude accounts directory for an older build's records.
internal/lymdirs/dirs.go:124: line length: // It holds the registry of Claude account numbers, the usage records, the session ledger and the sample logs, with their locks.
internal/lymdirs/dirs.go:134: line length: // ClaudeSamplesDirName is the directory under the machine-wide Claude account directory that holds one sample log per account.
internal/shuttleengine/accountkeeper.go:64: line length: // StatusLineCall is one run of a session's status line: the account and launch its command names, and the provider's payload.
internal/shuttleengine/claudeengine/accountrow_test.go:67: line length: // machineDirOf returns engine's machine-wide Claude account directory, which holds the usage records, the ledger and the sample logs.
internal/shuttleengine/claudeengine/accountstore.go:2: line length: // The account file is a cache under the hub's `.lym`, and the usage records sit in the machine-wide Claude account directory.
internal/shuttleengine/claudeengine/accountverbs.go:296: wrapped break: // Otherwise the payload's usage windows merge into the number's machine-wide usage record,
internal/shuttleengine/claudeengine/accountverbs.go:298: wrapped break: // A call naming its launch then stamps the launch in the session ledger with its account, hub, kind, model and last activity,
internal/shuttleengine/claudeengine/accountverbs.go:298: line length: // A call naming its launch then stamps the launch in the session ledger with its account, hub, kind, model and last activity,
internal/shuttleengine/claudeengine/accountverbs.go:300: wrapped break: // The last activity is the modification time of call.Activity, the launch's activity stamp,
internal/shuttleengine/claudeengine/claudeengine.go:174: wrapped break: // It names the session's kind, from spec.Role else spec.ConfigRole, its model key, the session id as its launch,
internal/shuttleengine/claudeengine/command_test.go:701: line length: // wantStatusLine followed by the session's kind and model, and the launch's session id as its launch, with no activity stamp.
internal/shuttleengine/claudeengine/doc.go:91: line length: // The first read of an account whose machine-wide record holds no reading takes, once, the newest per-hub reading by its read time.
internal/shuttleengine/claudeengine/doc.go:92: line length: // It looks in the `usage/<n>.json` an older build kept in the account directory of every hub the machine's hub record names.
internal/shuttleengine/claudeengine/doc.go:161: line length: // Every session gets the lym status line, which replaces the operator's own, the operator's own `lym claude` sessions included.
internal/shuttleengine/claudeengine/doc.go:162: wrapped break: // Its command names the launched number, the session's kind, the model key the launch resolved and the launch's id,
internal/shuttleengine/claudeengine/doc.go:168: wrapped break: // A call naming its launch also stamps the launch in the machine-wide session ledger `ledger.json`,
internal/shuttleengine/claudeengine/doc.go:170: wrapped break: // The last activity is the activity stamp's modification time,
internal/shuttleengine/claudeengine/doc.go:173: line length: // the time, each window's percentage and reset, and the kind and model of each launch on the account active within ten minutes.
internal/shuttleengine/claudeengine/doc.go:175: line length: // Ledger entries and samples older than a day are pruned on write, and the sample log is written only under the ledger's lock.
internal/shuttleengine/claudeengine/machineusage.go:16: wrapped break: // An account whose machine-wide record holds no reading and has never taken one first takes the newest per-hub reading,
internal/shuttleengine/claudeengine/machineusage.go:56: wrapped break: // takeHubReading merges the newest per-hub reading of account id in hubDirs into the machine-wide record at path,
internal/shuttleengine/claudeengine/machineusage.go:118: line length: // recordedHubAccountDirs returns the Claude account directory of every hub the hub record under the per-user lym state directory names.
internal/shuttleengine/claudeengine/sessionledger.go:2: wrapped break: // A status line call that names its launch stamps the launch's entry in the ledger,
internal/shuttleengine/claudeengine/sessionledger.go:4: line length: // The sample log is written only while the ledger's lock is held, so a reader of both under the ledger's lock sees them agree.
internal/shuttleengine/claudeengine/sessionledger.go:90: line length: // recordLaunch stamps launch with entry in the session ledger in dir, and samples the account's windows, under one hold of the ledger's lock.
internal/shuttleengine/claudeengine/sessionledger.go:93: wrapped break: // With windows holding a reading it appends a sample to the account's sample log,
internal/shuttleengine/claudeengine/sessionledger.go:120: line length: // activeLaunches returns the kind and model of each launch of ledger on account whose last activity lies within activeSpan of now.
internal/shuttleengine/claudeengine/sessionledger.go:135: line length: // appendSample appends sample to the sample log at path under the log's own lock, and prunes the samples older than ledgerPruneAge.
internal/shuttleengine/claudeengine/sessionledger_test.go:86: wrapped break: // TestClaude_RecordStatusLineStampsTheLedger pins the ledger entry and the samples a status line call writes,
internal/shuttleengine/claudeengine/statusline.go:1: line length: // statusline.go composes the status line command every launch sets, naming the account, kind, model and launch it records under.
internal/shuttleengine/claudeengine/statusline.go:87: wrapped break: // operatorStatusLineArgs returns the arguments that give the operator's own session on account number lym's status line,
