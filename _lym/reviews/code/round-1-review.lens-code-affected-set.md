```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads, asserts or describes it, and whether that is covered.

**Per change, the affected set:**

- **`go.mod`/`go.sum` bump to tenter v0.2.0.** Covered.
  - Callers in `internal/areaengine` (`Restrict`, `Ruleset`, `RulesFromPathGrants`, `GrantAccess`) keep their behaviour.
    v0.2.0 `Restrict` passes `TCPUnfenced`, and the area's access names (read, write, exec, ioctl, connect) map to the same bits.
  - `docs/area-contract.md:136` ("The network is not confined") still holds.
- **`internal/areacli/show.go` `areaContract`.** Covered.
  - The contract's JSON keys are unchanged, and so are the Inside lists: no area rule grants `MakeSocket` without write.
  - The network string matches v0.1.0's `networkReach` byte for byte, and Signals is unchanged.
  - The readers are `internal/areacli/area_test.go:828-839` (Connect and Read), `internal/areacli/cli_test.go:287`, `internal/areacli/doc.go:23`, `docs/overview.md:1139` and `docs/area-contract.md`. None is left wrong.
- **`cmd/lym/main.go`, the tenter mount, `run()` routing and the root hook return.**
  - Covered: `root.Long` "Available modules" (checked by `clitree_test.go:153`), the package doc of `cmd/lym/main.go`, the sandbox allowlist and `TestRegistration_AllModulesRegistered`. That test scans `internal/` only, so the external `cli.Command` needs no entry.
  - Not covered: `docs/overview.md` "## Module dispatch" and "## Modules" (finding 1).
  - Not covered: the `--json` and `--envelope` bullets in `pattern/PATTERN-cli-cobra.md` (finding 2).
- **`pattern/PATTERN-cli-cobra.md`, new section "Mounted tenter command".** Partly covered. Its flag claim is inaccurate (finding 2).
  - Declared PATTERN changes: the directive declares none, so there is nothing to check landed.
  - The `PATTERN.md` index line for PATTERN-cli-cobra ("a cobra subtree under one root") still holds for the mount.
- **`cmd/lym/clitree_test.go` `walkCommands` skip.** Covered. It runs only for the annotated subtree, so no command of lym's own is unwalked.
- **Commit messages.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. The mount commit repeats the flag inaccuracy (finding 2).

**Findings**

1. **MEDIUM · consistency · `docs/overview.md:461-497`**
   - The "Module dispatch" section still states that `run` "builds a fresh root, runs it through `clihelp.RunRoot`", that "All commands print JSON … on failure (exit code 1)", and that adding a module takes exactly the three `Command()` steps.
   - The diff makes `lym tenter` an exception to all three, and "## Modules" (from `docs/overview.md:497`) gets no `tenter` entry beside `quarry`'s (`docs/overview.md:1234`).
   - Evidence: `docs/overview.md:476-489`, `cmd/lym/main.go:108-110`, `cmd/lym/tentermount.go:124-126`.
   - Fix: add a tenter line to "## Modules", and state the mount's exception in "Module dispatch": no `RunRoot`, no JSON envelope, and the exit status comes from tenter's `ExitStatus`.

2. **MEDIUM · consistency · `pattern/PATTERN-cli-cobra.md`, new "Mounted tenter command" section**
   - The section, and the mount commit `d949b1f`, both say the subtree has "every verb and flag as tenter defines them".
   - In fact lym's root persistent flags `-v`, `--envelope` and `--json` reach the subtree, and tenter's own binary refuses all three with 125.
   - Observed: `lym tenter run -v /bin/true` and `lym tenter run --envelope /bin/true` run on. `lym tenter --json` and `lym tenter run --json /bin/true` print cobra's plain help and exit 0.
   - The same file's `--json` bullet ("prints a command's help as JSON") is now false inside the subtree, and the new section leaves that unsaid.
   - The change description names only `--json` and `--help` reaching the subtree, not `-v` or `--envelope`.
   - Evidence: `pattern/PATTERN-cli-cobra.md`, the `--json` and `--envelope` bullets and the new section; `cmd/lym/main.go:389`; `internal/clihelp/jsonhelp.go:150-174`; `_lym/landing/summary.md`, "Design decisions"; the `go run` outputs compared above.
   - Fix: state which root flags reach the subtree and what each does there, in the background, the commit message and the change description. Alternatively, keep those flags out of the subtree.

I created no throwaway repositories.

Tool calls:
1. Grep for the "Available modules" list, the registration test, and docs naming tenter: the manifest had no doc or registration reads.
2. Read the tenter mentions in `README.md`, `docs/overview.md`, `docs/area-contract.md`, `PATTERN-closed-area` and `PATTERN.md`, plus the registration test body: needed to find which docs describe the mount or the area contract.
3. Grep `docs/overview.md`, `README.md` and `docs/area-contract.md` for the CLI module listings (the quarry entry, `lym area show`) and the network wording: needed to find the module list a new mount should join.
4. Read `docs/overview.md` around the quarry entry and its section headings: needed to locate the "Module dispatch" and "Modules" sections.
5. Read `docs/overview.md`'s "Module dispatch" section, its `lym area show` text and its module bullets: needed to judge whether the diff left them stale.
