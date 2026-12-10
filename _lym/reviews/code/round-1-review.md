---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: cmd/lym/tentermount.go#newTenterCommand
    summary: lym's root persistent flags -v, --envelope, --json and -h reach the tenter subtree, so `lym tenter run --json prog` prints help and exits 0 and `lym tenter run -v prog` starts prog where `tenter` refuses each with 125; the goal asks for exactly tenter's behaviour, and the PATTERN section and change description claim every flag is tenter's
    fix: "Parent chooses one. (a) Accept the inherited root flags: the fixer then rewrites the `Mounted tenter command` section of pattern/PATTERN-cli-cobra.md and the `Design decisions` bullet of _lym/landing/summary.md, dropping \"with every verb and flag as tenter defines them\" and stating that lym's root persistent flags -v/--verbose, --envelope, --json and -h/--help reach the subtree: -v and --envelope are accepted and do nothing there, and --json prints cobra's plain help and exits 0 instead of JSON help or tenter's 125 refusal. (b) Keep the flags out: in cmd/lym/tentermount.go, run the mount under a host parent that declares none of lym's root flags (a fresh `&cobra.Command{Use: \"lym\"}` holding newTenterCommand(), given the args from the `tenter` word on), so tenter's own flag refusals apply; unverified: how a root flag before the mount (`lym -v tenter`) should then behave, which the UnknownVerbAfterARootFlag row of cmd/lym/tentermount_test.go pins as accepted today."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:478
    summary: "docs/overview.md's Module dispatch section still says run() always goes through clihelp.RunRoot and that all commands print JSON with exit code 1 on failure, and its Modules list has no tenter entry; `lym tenter` now bypasses RunRoot, prints tenter's plain lines and exits with tenter's status"
    fix: "In docs/overview.md, under `## Module dispatch`, after the sentence `It builds a fresh root, runs it through clihelp.RunRoot and returns the exit code;` add that an invocation reaching the mounted `lym tenter` subtree runs outside RunRoot, with no JSON envelope and no exit sweep, and exits with the status tenter's cli.ExitStatus answers; qualify `All commands print JSON` to exclude `lym tenter`. Under `## Modules`, add a `tenter` bullet beside the `quarry` one: the tenter module's own command mounted as `lym tenter` from cmd/lym/tentermount.go, with tenter's verbs, lines and exit statuses."
  - id: F3
    severity: LOW
    class: decision
    origin: handler
    location: internal/logger/logger.go#configureFromEnv
    summary: "lym's package initialisers run in every process of `lym tenter`, the hidden role processes before the restriction included, and the logger's init opens and creates LYM_LOG_FILE when it is set, printing a `logger:` line on stderr when the open fails; tenter's cli package doc asks a host to keep its package initialisers out of the subtree, and the goal says lym adds no behaviour"
    fix: "Parent chooses one. (a) Accept it: the fixer adds one line to the `Mounted tenter command` section of pattern/PATTERN-cli-cobra.md stating that lym's package initialisers still run in the subtree's processes, among them the logger opening LYM_LOG_FILE when set. (b) Remove it: make internal/logger open LYM_LOG_FILE on the first record written instead of in init, so a process that logs nothing, as the tenter subtree does, opens no file; unverified: every reader of the logger's output writer that expects the file open from init."
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: cmd/lym/tentermount.go#runTenterMount
    summary: "for an error that is no *cli.ExitError, tenter's own binary prints `tenter: <err>` before exiting 125, while runTenterMount exits 125 with no line; no path in tenter v0.2.0 reaches such an error today, so the gap is latent"
    fix: "In runTenterMount, keep the error root.Execute() returns; when it is non-nil and errors.As finds no *tentercli.ExitError in it, write one line `lym tenter: <err>` to root.ErrOrStderr() before returning tentercli.ExitStatus(err), as tenter's cmd/tenter main does for its own name."
---

### [MEDIUM] Root persistent flags change what `lym tenter` does

**Location:** `cmd/lym/tentermount.go#newTenterCommand`, with the flags declared at `cmd/lym/main.go:389` and `internal/clihelp/jsonhelp.go:155-156`.

**Issue:** The goal asks that `lym tenter <verb>` behave exactly as `tenter <verb>`, with no lym behaviour except the exit-status mapping.
Running both binaries shows otherwise:

- `lym tenter run --json /bin/true` and `lym tenter --json` print cobra's plain help, with lym's Global Flags, and exit 0.
  `tenter` refuses both with `unknown flag: --json` and 125.
- `lym tenter run -v /bin/true` and `lym tenter run --envelope /bin/true` accept the flag and go on to the start; here they stopped at the missing config directory.
  `tenter run -v /bin/true` refuses `-v` with 125.

The change description accepts `--json` and `--help` as its own design decision and cites tenter's package doc, which lets a host "accept what they do in the tenter subtree".
No ruling records that call against the goal's "exactly", and neither `-v` nor `--envelope` is named.
The new PATTERN section says "with every verb and flag as tenter defines them", which these runs contradict.
Fixing this means either accepting the inherited flags or rerouting the mount, so the parent decides.

### [MEDIUM] docs/overview.md's dispatch section no longer describes `run`

**Location:** `docs/overview.md:478`

**Issue:** The Module dispatch section says `run` builds a root, runs it through `clihelp.RunRoot` and returns its code.
It also says every command prints a JSON envelope with exit 1 on failure.
`cmd/lym/main.go:108-110` now sends a tenter invocation to `runTenterMount`, which prints tenter's plain lines and exits with tenter's own status, 125 for a usage error.
The Modules list names `quarry`, the other mounted external module, but not `tenter`.

### [LOW] lym's package initialisers run in tenter's role processes

**Location:** `internal/logger/logger.go#configureFromEnv`

**Issue:** tenter v0.2.0 re-runs `/proc/self/exe` as `lym tenter __tenter-confined-child` and `... __tenter-confined-restrict`, so lym's `main`, `newRoot` and every imported package's `init` run before tenter's role code.
Most of that is in-memory: `gitexec.SetKillReporter`, the registries and checks in `fabricengine`, `shellguard`, `claudeengine` and `clihelp`, `newRoot`'s tree building, which parses only the embedded shortcut file, and `lymtemp.Remove`, a no-op when no run directory was made.
The root hook returns at once, and the roles get their arguments unparsed.
The one exception is `logger`'s `init`.
When LYM_LOG_FILE is set, it opens and creates that file in each process, and if the open fails it prints a `logger:` line on stderr beside tenter's own lines.
tenter's `cli` package doc asks a host to keep its package initialisers out of the subtree.
Go gives no way to skip an imported package's `init`, so the parent either accepts the gap or has the logger open the file lazily.

### [NIT] A non-ExitError error exits silently

**Location:** `cmd/lym/tentermount.go#runTenterMount`

**Issue:** tenter's `cmd/tenter` main prints `tenter: <err>` for an error that carries no `*cli.ExitError`, then exits with `cli.ExitStatus(err)`, which is 125.
`runTenterMount` returns the same status but prints nothing.
On this path the root hook returns nil, every flag error goes through tenter's `SetFlagErrorFunc` and comes back as an `*ExitError`, and no `Args` validator can fail.
So no input reaches the gap today, but tenter's own binary and the mount would part ways once one does.

## Focus verdicts

- **Area contract** (`internal/areacli/show.go`): byte-identical to tenter v0.1.0's `ContractOf` for every ruleset `areaengine.Ruleset` builds.
  - The JSON keys and the `Signals` string are unchanged.
  - `areaNetworkReach` equals v0.1.0's `networkReach` byte for byte.
  - v0.2.0 adds a `socket` access name, and a rule that makes sockets without write now lands in `Sockets` as well.
    The area's access names (read, write, exec, ioctl, connect) never produce such a rule, so `Inside` is unchanged.
  - `NetworkAccessNone`/`LocalTCPDeny` passes `CheckNetwork`, so there is no panic.
    `Outside.Network` is the only network-derived field, and it is overwritten.
  - v0.2.0's `Restrict` passes `TCPUnfenced`, so the area still confines no network.
  - Not a defect.
- **Routing in `run()`**: without `TraverseChildren`, `Find` and `ExecuteC` resolve the same command.
  - `-v tenter`, `tenter --help`, `tenter --json` and `tenter --` all route to the mount.
  - `lym help tenter` is lym's own help verb, so it goes through `RunRoot` and prints the subtree's plain help.
  - A `Find` error arises only for a root-level unknown command, which is no tenter invocation.
  - Not a defect, apart from the flag behaviour in F1.
- **Hidden-role re-exec**: covered under F3.
- **Root hook early return**: skipping `checkAreaHub` and the hub-side setup is what the goal's "no lym behaviour" asks for.
  No PATTERN entry states a hook step as universal for every command:
  PATTERN-closed-area's area confinement is the supervisor's, not this hook's.
  Not a defect.
- **Exit status**: `tentercli.ExitStatus` maps nil to 0, an `*ExitError` to its status, and anything else to 125.
  Every error the mounted path can return is an `*ExitError` (see F4).
  `main` still runs `lymtemp.Remove` after `run` returns.
- **Tree-walk tests**: `walkCommands` skips only the annotated subtree, so no command of lym's own leaves the walk.
  The sandbox exclusion's Why is accurate: the mount is exercised by `cmd/lym/tentermount_test.go`.
- **`tentermount_test.go`**: it pins tenter's own line under `lym tenter`, status 125, an empty stdout and a root flag before the mount.
  The usage string and 125 are tenter's documented contract: the `cli` package doc names 125 for a usage error and the `Use` line.
  Pinning them is what proves the mount adds nothing.
  The commit messages and the PATTERN section match the code, except for the flag claim in F1.

## Rejected

- code-tests, MEDIUM, "no test pins the root hook's early return" (`cmd/lym/main.go:318`): the behaviour is not critical under the rubric.
  Without the return, `lym tenter` under an area hub is refused, and elsewhere the hook adds hub-side setup.
  Both fail closed or add steps; neither lands wrong code, loses data or corrupts a record.
- code-tests, LOW, "`tentermount_test.go` could live in `exitcode_test.go`": the diff adds one test with two rows for a new behaviour.
  Its assertions, an exact stderr line and an empty stdout, differ in shape from `exitcode_test.go`'s, so no broad test there holds them.
- code-scope, LOW, the silent non-ExitError exit: the same defect as F4, kept there at NIT because no input reaches it today.
