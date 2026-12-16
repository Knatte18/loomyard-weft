---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/driftcli/amend.go#checkParentCaller
    summary: "D3's change to drift defer's caller check (callerBy, checkParentCaller, the Amend and defer section of internal/driftcli/doc.go) did not land, yet the table admits the drift defer row, so every admitted sandbox drift defer is refused in the child"
    fix: "In internal/driftcli/amend.go, make the defer caller check admit a caller that sandboxhub.RunMayWrite permits for the hub of the run's worktree, as tendercli.refuseCaller does (internal/tendercli/cli.go:150): run the existing reach check first, ask sandboxhub.RunMayWrite only when the reach refuses, and refuse naming the cause when the permit read fails. Have callerBy record such a caller as the run's parent, as it records every named caller. Leave drift amend's check as it is (callerBy(\"amend\") at amend.go:60 keeps today's path). Update the Amend and defer section of internal/driftcli/doc.go to state the sandbox admission. Then drop the summary.md bullet that moves this permit to the broker change. Unverified: whether driftcli may import sandboxhub with no import cycle (tendercli already does)."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/sandboxcli/cli.go#Command
    summary: "The Long help text names config keys creel.sandbox_hubs, codex.home and codex.operator_home as Go string literals, which PATTERN-config-key-names forbids: a key named in a message is rendered by configengine's key-name helper from named constants"
    fix: "In internal/sandboxcli/cli.go, build Long with fmt.Sprintf, rendering the sandbox list key as creelconfig.KeyName(creelconfig.SandboxHubsKey) (import internal/creelconfig, as internal/sandboxhub/judge.go does). Drop the literal codex.home and codex.operator_home from Long and say instead that the engines' launch-prepared homes are refused, since sandboxhub.HelpText, printed right after Long, already renders those names through launchPreparedNames."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sandboxhub/records.go#printRecord
    summary: "printRecord opens the path before checking that it is a regular file, so a FIFO that a sandbox task's session leaves under _lym/ or .lym/logs|loom|shed/ blocks the open and hangs the records call instead of refusing it"
    fix: "In printRecord, call root.Lstat(rest) before root.Open(rest) and return the existing \"is no regular file\" refusal when the mode is not regular (a link to a regular file inside the root may be followed by keeping the post-open Stat check as well). Keep the file.Stat / IsRegular check after the open for the swap race."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/sandboxhub/judge.go#readFacts
    summary: "D2 requires the target hub to be recorded on this machine at the path its Bolt shortname names, as RunMayWrite checks; readFacts only looks the shortname up in the machine record and never reads the Bolt shortname at that path, so read rows, records and loom resume skip the check"
    fix: "In readFacts, after recordedHub(target) succeeds, read fabricengine.ReadShortname(fabriclayout.BoltDir(facts.HubPath)) (both already imported by sandboxhub.go in the same package) and, when it errors or differs from target, set facts.HubPathErr to an error naming the recorded path and the shortname found there, so Judge refuses with its existing hub-path refusal. Add a TestJudge row with HubPathErr set if no row covers that refusal."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/sandboxhub/table.go#table
    summary: "The board read rows admit flags D3 does not list: --body and --record on board get, --label, --project, --sort and --text on board list, --label and --text on board find"
    fix: "Remove the Flags of the board get, board list and board find rows in internal/sandboxhub/table.go, and the labelFlag and textFlag vars if then unused, and drop the summary.md Design decisions bullet on board read flags; update the TestJudge ReadOnUntentedSandbox row and the TestReadCommandLine ValueAfterEqualsAndAsNextWord row to a row with no flags (or move their flag cases onto a row that declares a repeated flag, such as config --set). Alternatively keep them if the parent records them as licensed."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sandboxcli/cli.go#readCommandLine
    summary: "An undeclared flag given without = is read as a switch, so the word after it becomes a positional and the line fails as too many positionals instead of reaching the judge's undeclared-flag or file-flag refusal and its way forward"
    fix: "In readCommandLine, when FlagKindOf reports the flag undeclared and the next word exists and does not open with -, take that word as the flag's value (i++), so the request reaches Judge, which refuses it as undeclared or as a file flag. Add the case words lyt board upsert {} --body-file x to TestReadCommandLine expecting the flag body-file=x."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sandboxcli/cli.go#readCommandLine
    summary: "Any word before -- equal to --json, --json=..., -h or --help turns the call into help, including a flag value or a payload, so lym sandbox lyt board list --json prints help and exits 0 instead of running or refusing the row"
    fix: "In readCommandLine, treat a help or --json word as a request for help only when it stands where the shortname or the verb path would be (before a row is named, that is, among words[0] and the verb-path words verbPath consumes); afterwards read it as an ordinary flag or positional, so the judge refuses an undeclared --json or -h. Adjust TestReadCommandLine's HelpWord row if its words change meaning."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:113
    summary: "The Merge danger blast radius names sandboxhub alone, but the diff also changes the detached driver every loom resume spawns (internal/loomcli/drivewiring.go spawnDetachedDrive), so a wrong driveEnviron breaks loom drivers on every hub"
    fix: "In _lym/landing/summary.md, change the line to **Blast radius:** loom"
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/sandboxcli/cli_test.go#TestHelpListsEveryRowAndTheRefusedConfigWrites
    summary: "The help test asserts static prose, the heading Refused config writes and the phrase no write of codex.home, which the rubric's test-economy rule counts as a new assertion on static text"
    fix: "In TestHelpListsEveryRowAndTheRefusedConfigWrites, drop the strings.Contains check on Refused config writes and no write of codex.home, keeping the per-row check over sandboxhub.Rows(); rename the test to TestHelpListsEveryRow. Unverified: that the remaining check still fails once a row stops rendering."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/sandboxhub/records.go:20
    summary: "dotLymLogsDir, dotLymLoomDir and dotLymShedDir redeclare as new literals the .lym subdirectory names that loomengine (loomDirName), shedrun (shedDirName) and logger (the logs literal in sink.go) already own, against PATTERN-code-conventions' one named constant"
    fix: "Export the owners' names (loomengine.loomDirName at internal/loomengine/config.go:60, shedrun.shedDirName at internal/shedrun/paths.go:30, and a logs directory constant in internal/logger beside sink.go:32), or declare them once in internal/lymdirs and have those owners use them, then build recordsRoots from them and delete the three local constants. Unverified: that sandboxhub may import loomengine and shedrun with no cycle; naming them in lymdirs avoids the question."
  - id: F11
    severity: NIT
    class: consistency
    origin: handler
    location: internal/sandboxhub/runner.go#ChildEnv
    summary: "Doc comments lean on other named symbols, against scribe's self-contained rule: ChildEnv's names keptEnvNames, and Result's and cappedBuffer's name OutputCap"
    fix: "In internal/sandboxhub/runner.go, reword ChildEnv's doc to say what it keeps (the shipped agent policy's kept variables without LYM_*, and the variables that locate the user's session) instead of naming keptEnvNames, and reword the Result and cappedBuffer docs to say the output cap of 8 MiB instead of naming OutputCap."
---

### [BLOCKING] drift defer's sandbox caller permit is missing

**Location:** internal/driftcli/amend.go#checkParentCaller

**Issue:** The Goal takes the Sketch's record whole, and D3 names this change: `callerBy` and `checkParentCaller` in `internal/driftcli/amend.go` and the Amend and defer section of `internal/driftcli/doc.go`.
The Goal leaves only the broker request, the daemon's wait and stop, and the keep-warm text to sandbox-verb-broker.
The diff touches no `internal/driftcli` file, and `summary.md` moves the permit to the broker change on the writer's own call.
The table still admits `drift defer` (`table.go`, `SlugIsArgument`).
The child's `callerBy("defer")` (`internal/driftcli/cli.go:377`) runs `checkParentCaller`, which refuses every caller that is not the run's parent (`amend.go:132-151`).
So every admitted sandbox `drift defer` is refused in the child.

### [BLOCKING] The Long help text hard-codes config key names

**Location:** internal/sandboxcli/cli.go#Command

**Issue:** `Long` spells `creel.sandbox_hubs`, `codex.home` and `codex.operator_home` as literals.
`PATTERN-config-key-names` requires a key named in a message to be rendered in Go by configengine's key-name helper from named constants.
The rest of the diff does that, through `creelconfig.KeyName` and `launchPreparedNames`.
No test enforces the rule, so no gate decided it.

### [MEDIUM] A FIFO under a records root hangs the records row

**Location:** internal/sandboxhub/records.go#printRecord

**Issue:** `root.Open(rest)` runs before the regular-file check.
Opening a FIFO for reading blocks until a writer appears.
A sandbox task's own session can leave one under `_lym/`, which makes `lym sandbox <hub> records <slug> _lym/<fifo>` hang instead of refusing.
D6 asks for a regular file only.

### [MEDIUM] The judge skips D2's check of the target's Bolt shortname

**Location:** internal/sandboxhub/judge.go#readFacts

**Issue:** D2: "The target hub must be recorded on this machine with the path its Bolt shortname names, as `sandboxhub.RunMayWrite` requires today."
`readFacts` takes `recordedHub(target)` on trust, and it never compares the Bolt shortname at that path the way `RunMayWrite` does.
For a write row, the child's own guards still catch a mismatch.
For a read row, `records` or `loom resume`, nothing does.

### [LOW] Board read rows admit flags D3 does not list

**Location:** internal/sandboxhub/table.go#table

**Issue:** D3 lists `board get`, `board list` and `board find` with no flags.
The diff admits `--body`, `--record`, `--label`, `--project`, `--sort` and `--text` on them, on the summary's own design call.
None of them names a file, so the risk is small, but no answer key licenses the widening.

### [LOW] An undeclared flag's value is misread as a positional

**Location:** internal/sandboxcli/cli.go#readCommandLine

**Issue:** `board upsert '{}' --body-file x` fails as "more positionals than the row takes", so the judge's file-flag refusal and its way forward never show.

### [LOW] Help words anywhere before `--` turn the call into help

**Location:** internal/sandboxcli/cli.go#readCommandLine

**Issue:** `board list --json`, `board find -h` and `--why --help` print help and exit 0.
An agent reads that as success, though no row ran and none was refused.

### [LOW] Blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:113

**Issue:** `spawnDetachedDrive` now sets the environment of every detached loom driver.
That reaches beyond `sandboxhub`.

### [LOW] Help test asserts static prose

**Location:** internal/sandboxcli/cli_test.go#TestHelpListsEveryRowAndTheRefusedConfigWrites

**Issue:** The rendered rows are behaviour.
The heading text and one rule phrase are static prose.
The acceptance criterion for the help is a `Review:` item, not a test.

### [LOW] The `.lym` subdirectory names are duplicated

**Location:** internal/sandboxhub/records.go:20

**Issue:** If an owner renames `loom`, `shed` or `logs`, the records row reads a stale root, and nothing catches it.

### [NIT] Doc comments refer to other symbols

**Location:** internal/sandboxhub/runner.go#ChildEnv

**Issue:** `ChildEnv`, `Result` and `cappedBuffer` describe themselves through `keptEnvNames` and `OutputCap`.

## Rejected

- code-affected-set finding 3 (the `agentPolicyEnvNames` copy of `grants.yaml`'s env.keep): no Go file embeds or reads `internal/tenting/agentpolicy/grants.yaml` at run time, since `internal/tenting/tenting.go` names it only as a source path, so the runner has nothing to derive the list from. The tier-0 sync test that parses the file with tenter's parser is the held contract.
