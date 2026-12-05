```yaml
lens: code-affected-set
outcome: reported
```

The affected-set lens is done: one finding, a stale `docs/overview.md` area entry. Every other caller, test, doc and pattern rule touched by the diff is covered.

**Per change, what reads or describes it, and whether the diff covers it**

- **Supervisor verbs `window`, `hibernate` and `deploy` added** (`areaengine/protocol.go`, `supervisor.go`):
  - `servedVerbs`, the `handle` switch and the client test (`client_linux_test.go`, now asks for `no-such-verb`): covered.
  - `areaengine/doc.go`: covered.
  - `docs/overview.md:1068` still lists only `boot`, `attach-scope`, `cap-memory`, `kill-scope` and `slack-relay`: **not covered** (F1).
- **Land row inside an area records a pending deploy instead of skipping it** (`battenshed/land.go`, `battencli/land.go`):
  - `LandDeps.RecordAreaDeploy` is wired in `battencli` and the test fixture `land_test.go`: covered.
  - `battenshed/doc.go`: covered.
  - No `.go` or `.md` file outside `_lym` still holds the old notice text ("skipped inside the area" or "deploy by hand"): covered.
  - `docs/overview.md:1069-1070` still says the Land row "skips a due `landing.deploy` and posts a notice that the deploy is made by hand from a host shell": **not covered** (F1).
  - `contracts/orchrole/orch-role.md:413` describes the Land row in general terms and was already true before this diff: no finding.
- **New `lym area deploy` and hidden `lym area place-window`** (`areacli/cli.go`):
  - `areacli/doc.go` and the group's Long text: covered.
  - `docs/overview.md:1059-1060` lists `init`, `show`, `start`, `stop` and `slack-setup`, and the hidden `supervise`, `exec`, `boot-session`, `attach-client` and `git-credential`. It names neither `deploy` nor `place-window`: **not covered** (F1).
- **Host form of `lym reed attach` (`--hub`, `--hub-key`, `--worktree`)**:
  - The reedcli pre-run skip, the attach Long text, `reedcli/doc.go` and `cli.go`'s package comment: covered.
  - The only producer of these flags is `areacli/hostexits.go`, through its own constants for the flag names: consistent.
- **`lym reed window` inside an area routes to the verb**:
  - The window Long text, the `--title` help and `reedcli/doc.go`: covered.
  - The overview's reed window title text at line 660 describes the path outside an area and is still true: no finding.
- **`termwindow.KonsoleSeparateArguments`**: its one caller is `areacli/hostexits.go`; package doc and test are updated: covered.
- **Hibernate inside an area goes through the verb** (`hibernatecli`):
  - `deps.go`, `doc.go` and `spawn.go`: covered.
  - The supervisor's refusal names "hibernate it from a host shell", not the denied `systemctl hibernate` form, so it complies with `PATTERN-refusal-way-forward`.
- **`lym ide` refuses inside an area**: the idecli package comment is covered. The overview's ide lines describe the commands themselves and need no change.
- **New area deploy record `deploy.json`**: its only readers and writers are `areaengine` and `areacli`, documented in the `areaengine` doc's bound line. It lives in the area state directory, not under `.lym`, as `PATTERN-lym-files` and the closed-area entry allow.
- **PATTERN changes**: the directive declares none, so there is nothing to check. `PATTERN-closed-area` ("a host exit only as a supervisor verb, never an area's command line") matches the diff. The child-processes background says only the area supervisor subreaps, and that still holds.
- **Commit messages**: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The one test change, in `client_linux_test.go`, renames the verb it sends and loosens no assertion.

**Findings**

- **F1**
  - severity: MEDIUM
  - class: consistency
  - location: `docs/overview.md:1057-1070` (the **area** entry)
  - summary: the diff changes the area module's verbs and the Land row's behaviour inside an area, but the overview's area entry still describes the old state:
    - it lists neither `lym area deploy` nor the hidden `place-window`;
    - it says the supervisor serves only `boot`, `attach-scope`, `cap-memory`, `kill-scope` and `slack-relay`;
    - it says the Land row skips the deploy and that the deploy is made by hand.
  - evidence:
    - `docs/overview.md:1059-1060`, `docs/overview.md:1068` and `docs/overview.md:1069-1070`, as read.
    - The new verbs are at `internal/areaengine/protocol.go:38-45` and `internal/areacli/cli.go:218-219`.
    - The new Land row behaviour is at `internal/battenshed/land.go:333-336`.
  - fix: name `deploy` among the operator verbs and `place-window` among the hidden ones, add `window`, `hibernate` and `deploy` to the served-verb list, and replace the skip sentence. The new sentence says the Land row records the landed commit as a pending deploy through the supervisor and posts a notice naming `lym area deploy`.

No throwaway repositories were created.

Tool calls:
1. Grep across code and docs for the old notice text, the supervisor's verb list, `lym area deploy` / `place-window` / `lym ide`, and hibernate mentions: the manifest had read no `docs/`, `contracts/` or `pattern/` text describing these.
2. Read the `docs/overview.md` area lines and `contracts/orchrole/orch-role.md` around the Land row, and checked the range's doc diff and rules naming the overview: the first search pointed at these lines, which the manifest lacked.
3. Read `docs/overview.md` lines 1048-1056, the area research study's exit rows, and `desktophook`'s doc: to place the area entry's start and check the research study, which the manifest lacked.
4. Grep for the area entry's verb list in `docs/overview.md`: to confirm which operator and hidden verbs that entry lists.
