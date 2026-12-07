```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** For each change the diff makes, I checked what reads, calls or asserts it, and what it leaves wrong.

**What each change reaches, and whether it is covered:**
- **`statusLineCommand` gains the `machineDir` parameter and returns the cached shell command.**
  - Callers `Prepare`, `OpenLaunch` and `operatorStatusLineArgs` (and through it `OperatorLaunch`) are all updated. Covered.
  - Tests that assert the command:
    - `accountenv_test.go:332` was updated.
    - `command_test.go:702` (through `checkOpenCreelFiles`) was updated.
    - `command_test.go:727` uses `HasSuffix " --launch '&lt;id&gt;'"`. It still holds, because the open launch has no `--activity` and the command ends with `exec &lt;lym …&gt;`.
    - `accountswitch_test.go:307` uses `Contains "claude statusline '2'"`. It still holds.
    - `statusline_integration_test.go` is new.
    - Covered.
- **New `lymdirs.ClaudeStatusLineDirName` and the cache file shape (due second, then the line).**
  - Writer: `writeStatusLineCache`. Readers: the shell command and the doc in `claudeengine/doc.go`, which was updated.
  - Write access: `docs/area-contract.md:34` already grants write on `claude-accounts`, so creating the subdirectory in an area is allowed. Covered.
  - `lymdirs` comment updated. Covered.
  - `pattern/PATTERN-lym-files.md` "Machine-wide state" section was not updated. Not covered: finding 1.
  - `docs/reference/claude-accounts.md:333-341` was not updated. Not covered: finding 2.
- **`RecordStatusLine` writes the cache and returns an error when the write fails.**
  - Caller: the `claudecli` statusline verb, through `output.Err`.
  - Docs: the `accountverbs.go` doc comment and `claudecli/doc.go` Long text were updated.
  - Covered.
- **`recordLaunch` pruning removes the cache.**
  - The doc comment was updated. `sessionledger_test` asserts the removal.
  - No other writer deletes ledger launches; the grep shows `delete(ledger.Launches` only here.
  - Covered.
- **`claudecli` statusline verb:**
  - It gains `SkipStencilSeedAnnotation`. The gate in `cmd/lym/stencilseed.go:skipStencilSeed` reads it, and `claudecli/doc.go` was updated. Covered.
  - `currentHubPath` is removed and replaced by `workingLocation` and `machineKeeperAt`. `machineKeeper`'s other callers go through `withMachineKeeper` and behave the same. Covered.
- **`waitFarmStatus` tick changes from 10 ms to 250 ms.** It is test-only and nothing else reads it. Covered.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none needed: no check in a test that exists at the base is loosened, and the diff fixes no bug.
- **Declared PATTERN changes.** None are declared, so nothing is owed.

**Findings:**

1. **MEDIUM, consistency.** Location: `pattern/PATTERN-lym-files.md:69-75`.
   - The diff adds a file to the machine-wide Claude account directory that this background section misdescribes.
   - The section lists that directory's contents as the registry, usage records, ledger and sample logs.
   - It also states two facts the new cache file breaks:
     - "It is Go-written JSON read and rewritten through `internal/state`." The cache is plain text, written through `fsx.AtomicWriteBytes` (diff `statusline.go:318-326`).
     - "Each file's lock sits beside it." The cache has no lock.
   - The diff updates only the `lymdirs` and `claudeengine` comments (diff `lymdirs/dirs.go:170-190`, `accountregistry.go:48-50`).
   - Fix: add the cached status line files to the section's list, and say they are atomically replaced plain-text files with no lock, read by the launch's status line shell command.

2. **LOW, consistency.** Location: `docs/reference/claude-accounts.md:333-341`.
   - The user reference still says the status line runs lym and records the account's usage "as the session works".
   - It names only the ledger and samples as living under `claude-accounts`.
   - It does not say that a launch's status line prints a cached line without recording anything for half a minute after each recorded call, or that the cache files live there.
   - Fix: add one bullet saying the status line caches its line per launch under `claude-accounts`, and that it records a reading at most about every half minute.

Tool calls:
1. Grep for tests and docs that read the status line command and the account-directory contents. My context lacked the test assertions outside the diff and any reference-doc lines beyond 325-345.
2. Read `docs/area-contract.md:30-38` and the `PATTERN.md` mentions. My context lacked the area write grant's wording, which decides whether the new subdirectory is writable in an area.

No throwaway repositories created.
