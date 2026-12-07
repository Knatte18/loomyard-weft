---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:69
    summary: The Machine-wide state background lists the Claude account directory's files without the new status line cache, and says every file there is Go-written JSON through internal/state with a lock beside it, which the cache is not.
    fix: "In pattern/PATTERN-lym-files.md, section `## Machine-wide state`, extend the bullet at line 69 to name the cached status lines, one per launch under `lymdirs.ClaudeStatusLineDirName`. Add one bullet after line 75 saying a cached status line is a plain-text file, the due Unix second then the line, replaced atomically and taking no lock, since the launch's status line shell command reads it. Leave the PATTERN.md one-line rule unchanged."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:1
    summary: The change description claims the cached path and the leaner verb make the status line cheaper, but gives no after figure from the changed code; its one timing figure is the old path's cost.
    fix: "Measure on this branch and add the figures to _lym/landing/summary.md under `## What changes`. First, the wall time of 20 runs of the built status line command under `sh` with a standing cache. Also name the processes it starts, `sh` and `date`, as the sign that it took the cached path. Second, the wall time of 20 runs of the branch's `lym claude statusline <n> --launch <id>` with a payload on standard input. Say these figures are after the change, and say which binary the existing 40 to 48 ms figure was taken with. If the fixer cannot take a figure, drop the matching claim of improvement: \"cheaper verb\" and \"close to free\"."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/statusline.go:74
    summary: When the builtin printf fails, for example on a closed standard output, the `||` fallback execs lym after the payload is already drained, which breaks the doc comment's promise that lym gets the payload unread.
    fix: "In cachedStatusLineCommand, replace the `A && B && { drain; printf; } || exec lym` chain with an if/else, so only the cache check chooses the branch: `if { read -r due && read -r line; } 2>/dev/null <'<cache>' && [ \"$(date +%s)\" -lt \"$due\" ] 2>/dev/null; then while read -r payload; do :; done; printf '%s\\n' \"$line\"; else exec <command>; fi`. Update the two literal expectations of the command string, in accountenv_test.go (TestPrepare_ExportsTheResolvedAccount) and command_test.go (checkOpenCreelFiles), to match. TestStatusLineCommand_PrintsTheCachedLineUntilItFallsDue keeps its rows unchanged."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountverbs.go:384
    summary: A failed cache write returns an error after the usage, ledger and sample are already recorded, so the session shows an error in place of a correctly recorded line, though a missing cache only means the next refresh runs lym.
    fix: "In RecordStatusLine, when writeStatusLineCache fails, log it with logger.Warn, naming the launch and the error, and go on to return line. Add the import github.com/Knatte18/loomyard/internal/logger to accountverbs.go, which does not import it yet. Update the doc comment to say a cache that cannot be written is logged and the line is still returned."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/sessionledger.go:147
    summary: A cache file whose removal fails, or a `.tmp-` file an interrupted atomic write leaves in statusline/, outlives its launch, and nothing removes it later because the ledger entry is already gone.
    fix: "In recordLaunch, after the launch prune loop, remove every entry of the statusline directory under dir whose modification time lies more than ledgerPruneAge before now, `.tmp-` files included. Do it through one helper in statusline.go beside removeStatusLineCache, which logs a failed removal the same way. Then the per-launch removal in the loop can stay or be dropped in favour of the sweep. Extend the pruning subtest of TestClaude_RecordStatusLineStampsTheLedger with an old orphan file under statusline/ that has no ledger entry, and assert it is removed."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:333
    summary: The user reference still says the status line runs lym and records usage as the session works, and does not mention that a launch's status line prints a cached line for half a minute after each recorded call, or that the cache files live under claude-accounts.
    fix: "In docs/reference/claude-accounts.md, after the bullet at lines 336-341, add one bullet. It says a launch's status line caches its line under `claude-accounts`, prints that line without running lym for half a minute after each recorded call, and so records a reading at most about every half minute, with the minute refresh still sampling the account."
---

### [MEDIUM] PATTERN-lym-files misdescribes the machine-wide Claude account directory

**Location:** pattern/PATTERN-lym-files.md:69

**Issue:** The diff adds `statusline/<launch>` under the machine-wide Claude account directory (`lymdirs.ClaudeStatusLineDirName`, written by `writeStatusLineCache` through `fsx.AtomicWriteBytes`).
The background's Machine-wide state section still lists only the registry, usage records, ledger and sample logs.
It says what lives there "is Go-written JSON read and rewritten through `internal/state`" and that "each file's lock sits beside it", and neither holds for the cache.
The diff updates the `lymdirs` and `claudeengine` comments but not the repository's rule background that describes the same directory.

### [MEDIUM] The change description's claims of improvement carry no after figure

**Location:** _lym/landing/summary.md:1

**Issue:** The summary gives the cost of one `lym claude statusline` call, 40 to 48 ms, and the 16 ms start of the binary.
It then claims the cached command starts nothing but `date`, and that the verb is cheaper through the stencil seed skip and a single working-directory resolve.
No figure measures the cached path or the changed verb on this branch, and nothing shows the existing figure's command took the path the diff changes.
The rubric's "Claims of agreement or improvement" bullet requires before and after figures from the current code.

### [LOW] A failed printf runs lym after the payload is drained

**Location:** internal/shuttleengine/claudeengine/statusline.go:74

**Issue:** The command chains `cache check && { drain; printf; } || exec lym`.
In this session's runs under dash, bash and busybox, with standard output closed, `printf` failed and the fallback ran (`LYM-RAN` printed after `printf: I/O error`).
Lym then reads an empty payload and stamps a ledger entry with no reading and a cache of the account label alone.
No record is corrupted, but the doc comment's "A missing, unreadable or due cache runs command with the payload still unread" no longer holds on this path.

### [LOW] A failed cache write turns a recorded call into a refusal

**Location:** internal/shuttleengine/claudeengine/accountverbs.go:384

**Issue:** `RecordStatusLine` writes the usage, stamps the ledger and samples, then returns an error when `writeStatusLineCache` fails.
`claudecli` prints that error through `output.Err` in place of the status line, though the reading was recorded.
The cache only saves later calls: without it the next refresh runs lym, as before the change.

### [LOW] Cache files can outlive their launches

**Location:** internal/shuttleengine/claudeengine/sessionledger.go:147

**Issue:** `removeStatusLineCache` logs a failed removal and leaves the file, but the loop deletes the ledger entry in the same pass, so no later prune finds that launch again.
A `.tmp-` file that `fsx.AtomicWriteBytes` (`internal/fsx/fsx.go:57`) leaves after an interrupted write in `statusline/` also has no remover.
The files are small, but nothing bounds the directory once either case occurs.

### [LOW] The account reference does not describe the cached status line

**Location:** docs/reference/claude-accounts.md:333

**Issue:** The reference says the status line "records the account's usage windows as the session works" and names only the ledger and samples under `claude-accounts`.
After this diff, an event-driven refresh within half a minute of a recorded call prints the cached line and records nothing, and the cache files sit in that directory.

## Rejected

- Launch id reuse across a resume or account change (focus 2): a resume keeps its launch or session id, and per `claudeengine.go:187-189` it stays on the account its run record names, so the cached line belongs to the same account. A mismatch after an account move would last at most `statusLineCacheSpan`, after which lym runs and records under the account the command names. Not a defect.
- Readers that depend on every event reaching lym (focus 1): a launch's reservation is dropped by its first call, which finds no cache. Active-launch counting uses a ten-minute `activeSpan`, sampling keeps its one-minute spacing through the timed run, and the usage record is at most half a minute staler. None of these readers needs every event.
- `writeStatusLineCache`'s own `MkdirAll` repeats what `fsx.AtomicWriteBytes` does: no behaviour depends on it. Not raised.
- The Merge danger call: a revert leaves the commands of sessions already launched reading a cache that falls due and then runs lym, the old behaviour. `two-way` holds, and `claudeengine` names the module whose sessions' status lines and account records the change can break.
- Scope: every goal point is built or soundly shown not to apply. The status line shows no run state, and the only loop that polls `lym gate status` is the farm integration test's wait, which the diff slows to 250 ms.
