The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/hubreconcile/ensure_crossmodule_integration_test.go:47: line length: // The board's slack.yaml holds a value the reinterpretation leaves alone, so the walk marks it done and mails nothing of it.
internal/hubreconcile/ensure_integration_test.go:2: line length: // One flow walks a stale hub holding every kind of change a walk carries, then walks it again, as a pair call and as a failed walk.
internal/hubreconcile/ensure_integration_test.go:3: wrapped break: // Others cover the skips and retries, pairs that come and go, a failed board write, the hub's beam settings,
internal/hubreconcile/ensure_integration_test.go:356: wrapped break: // The walk keeps keys a newer binary wrote, moves old keys, renames retired values,
internal/hubreconcile/ensure_integration_test.go:494: line length: // Each worktree commits its own reconciled files once: the prime its loom.yaml and beam.yaml, the pair its beam.yaml alone.
internal/hubreconcile/ensure_integration_test.go:612: wrapped break: // TestEnsure_SkipsAMidMergeWorktreeAndRetries walks a stale hub with two concurrent calls, which land one board commit
internal/hubreconcile/ensure_integration_test.go:614: line length: // A worktree mid-merge is then left unwritten and the stamp absent, whether a fabric merge record or a foreign MERGE_HEAD marks it;
internal/hubreconcile/ensure_integration_test.go:682: wrapped break: // TestEnsure_WalksPairsThatComeAndGo walks a stale hub where a pair is registered during the walk,
internal/hubreconcile/ensure_integration_test.go:780: wrapped break: // The board holds a value a reinterpretation rewrites, a per-task beam setting, an entry's old run_settings key,
internal/hubreconcile/ensure_integration_test.go:795: line length: // The overview and the profiles template base are dropped from the board, so the failed walk writes them and must remove them again.
internal/hubreconcile/ensure_integration_test.go:895: line length: // The board's autonomy moves into the prime's file, committed there, and stays in the board's file until the upstream holds it;
internal/hubreconcile/ensure_integration_test.go:898: line length: // The board's slack.yaml holds a value the reinterpretation flags, and a mail the notifier reports not posted leaves the walk done.
internal/hubreconcile/ensure_integration_test.go:1208: wrapped break: // While the board's remote is unreachable, the walk skips the hub-wide write: nothing is committed or carried,
internal/hubreconcile/ensure_integration_test.go:1210: wrapped break: // Once the board has no remote, the walk ends done: the reinterpretation's marker is committed, the run_settings are carried,
internal/hubreconcile/ensure_integration_test.go:1210: line length: // Once the board has no remote, the walk ends done: the reinterpretation's marker is committed, the run_settings are carried,
internal/hubreconcile/testmain_integration_test.go:2: line length: // It installs, once for the binary, a detached board sync and an orch notifier, which record each call under its board dir.
internal/hubreconcile/testmain_integration_test.go:38: wrapped break: // It installs the recording board sync and notifier, heddle's worktree seam and the test-only reinterpretation,
