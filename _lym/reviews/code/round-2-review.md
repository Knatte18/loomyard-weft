---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: consistency
    location: cmd/lym/tentermount.go#tenterMountAnnotation
    summary: "The arbiter's ruling arbiter-r1-53e266 (option a) is not applied: pattern/PATTERN-cli-cobra.md's `Mounted tenter command` section, the `What changes` and `Design decisions` bullets of _lym/landing/summary.md, and the doc comment of tenterMountAnnotation in cmd/lym/tentermount.go still say the mount keeps every verb and flag as tenter defines them, while lym's root persistent flags -v/--verbose, --envelope, --json and -h/--help reach the subtree (`lym tenter --json` prints cobra's plain help with lym's Global Flags and exits 0)"
    fix: "In pattern/PATTERN-cli-cobra.md, `### Mounted tenter command`, first line: drop \", with every verb and flag as tenter defines them\" and add a line stating that lym's root persistent flags -v/--verbose, --envelope, --json and -h/--help reach the subtree: -v and --envelope are accepted and do nothing there, and --json prints cobra's plain help and exits 0 instead of tenter's 125 refusal, as tenter's cli package doc lets a host accept. In _lym/landing/summary.md, drop \", with every verb and flag as tenter defines them\" from the `cmd/lym/tentermount.go mounts ...` bullet under `## What changes`, and rewrite the `Design decisions` bullet `lym's global --json and --help reach the subtree and print tenter's plain help` to the same statement of the four root flags as in the pattern section. In cmd/lym/tentermount.go, change the tenterMountAnnotation doc comment's first line from \"mounted with its verbs and flags as tenter has them\" to \"mounted with tenter's verbs and flags\" or drop that clause. No code change to the mount."
  - id: F2
    carries: F3
    severity: LOW
    class: consistency
    location: internal/logger/logger.go#configureFromEnv
    summary: "The arbiter's ruling arbiter-r1-50513b (option a) is not applied: the fix site is pattern/PATTERN-cli-cobra.md's `Mounted tenter command` section, which still does not state that lym's package initialisers run in the subtree's processes, the hidden role processes included, among them the logger opening and creating LYM_LOG_FILE when it is set"
    fix: "In pattern/PATTERN-cli-cobra.md, `### Mounted tenter command`, add one line: lym's package initialisers still run in the subtree's processes, the hidden role processes before the confinement included, among them the logger opening and creating LYM_LOG_FILE when it is set. internal/logger is not changed."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
    answer: "docs/overview.md now says an invocation reaching `lym tenter` runs outside RunRoot with no envelope and no exit sweep and exits with cli.ExitStatus, qualifies `All commands but lym tenter print JSON`, and lists a tenter module bullet."
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: "runTenterMount now prints one `lym tenter: <err>` line to root.ErrOrStderr() for an error with no *tentercli.ExitError in its chain, then returns tentercli.ExitStatus(err), as tenter's cmd/tenter main does."
---

Incremental round over the fixes in `cmd/lym/tentermount.go` and `docs/overview.md`, judged against the decision record's goal and its two round-1 rulings.

What I checked:

- The review range `c096833e..HEAD` holds four commits: the tenter bump with the area contract, the mount, and the F2 and F4 fixes. None carries a trailer.
- Read tenter v0.2.0's `cli` package doc, `command.go`, `exit.go` and `cmd/tenter/main.go`.
  `runTenterMount` now matches tenter's own main: it prints a line only for an error that is no `*ExitError` and exits with `ExitStatus`.
- Ran `go run ./cmd/lym` with `tenter --json`, `--json tenter`, `tenter -v`, `tenter run --bogus`, `--bogus tenter`, `tenter --help`, `help tenter`, `--json` and `--help`.
  The tenter usage errors print `lym tenter: ...; usage: ...` with status 125.
  `--json` and `--help` in the subtree print cobra's plain help, listing lym's Global Flags, and exit 0.
  The root's `--json` index and `--help` list `tenter`.
  `--bogus tenter` takes the root path and gets lym's JSON error, since cobra's `Find` reads `tenter` as the unknown flag's value; that is lym's own root refusing its own argument, so I raise nothing on it.
- `lym gate test ./cmd/lym -- -run 'TestTenterMount|TestCLITree'`: 87 passed, 0 failed.

Both open findings are the round-1 rulings' text changes. No commit of the range makes them.
The parent ruled both in scope, so they are carried as `consistency` fixer work.
The code fixes are correct, and I found no new BLOCKING defect on a changed hunk.

### [MEDIUM] Ruling arbiter-r1-53e266 not applied: docs still claim every flag is tenter's

**Location:** `cmd/lym/tentermount.go#tenterMountAnnotation`, with fix sites in `pattern/PATTERN-cli-cobra.md` and `_lym/landing/summary.md`

**Issue:** The ruling accepted that lym's root flags reach the subtree and told the fixer to say so in the pattern section and the change description.
Both texts, and the annotation's doc comment, still say every flag is as tenter defines it.
The summary also says `--json` prints "tenter's plain help", but what prints is cobra's default help with lym's `Global Flags` block, and standalone `tenter --json` refuses with 125.

### [LOW] Ruling arbiter-r1-50513b not applied: package initialisers in the subtree go unstated

**Location:** `internal/logger/logger.go#configureFromEnv`, with the fix site in `pattern/PATTERN-cli-cobra.md`

**Issue:** The ruling accepted that lym's package initialisers run in the subtree's processes and told the fixer to add one line saying so to the `Mounted tenter command` section.
That section is unchanged since round 1.
