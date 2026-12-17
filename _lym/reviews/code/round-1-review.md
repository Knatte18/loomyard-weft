---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/role-intake.md:40
    summary: The new orch role rule leaves setting board.intake_trusted_logins to the operator without naming the vet-issue row or pointing at lym beam autonomy, which PATTERN-autonomy-table forbids
    fix: "In contracts/orchrole/role-intake.md, replace line 40 (\"Only the operator sets that key, and `lym config` refuses it from your session.\") with a sentence that names the row, such as: \"Setting that key is the `vet-issue` row's step in `lym beam autonomy`, and `lym config` refuses it from your session.\" Leave lines 38-39 and 41-42 as they are. Leave plugins/ly/skills/board/SKILL.md unchanged, since it is a command's skill and not the board-policy skill the rule binds."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Tests"
    summary: The change description and commit 2d12d7bd4 say the TestCLI reseeding makes internal/boardcli cheaper, but give no package_costs counts, so the claim is unsupported
    fix: "In the Tests section of _lym/landing/summary.md, after the sentence \"The aim is fewer command runs in a package near its CPU allowance; every case is kept.\", add the result in counts. Take internal/boardcli's tier1 baseline counts and its newest measured counts (processes, git processes, CPU time) from `lym gate report`'s package_costs on this branch, and give both. If the report holds no newest figure for the package on this branch, replace the sentence with one that states only the aim and that every case is kept, and make no claim of a saving. Unverified: whether lym gate report on this branch already holds a measured figure for internal/boardcli."
---

### [BLOCKING] Role text leaves the key to the operator without naming its row

**Location:** `contracts/orchrole/role-intake.md:40`

**Issue:** The diff puts `board.intake_trusted_logins` under the `vet-issue` row of the settlement table (`internal/stopclass/actions.go`, the `ActionVetIssue` row's `keys`), and that row's `enforcedBy` is this role file.
PATTERN-autonomy-table, under "The orch reads the table, and no prose restates it", says a rule of the orch's role text that leaves a step to the operator names the row by id and points at `lym beam autonomy`.
It also says a rule that reads "only on the operator's word" and names no row is a second copy of the table's off column.
The new sentence "Only the operator sets that key, and `lym config` refuses it from your session." is that kind of rule, and it names no row.
The same bullet names the `vet-issue` row at line 28, but only for vetting an issue.

### [MEDIUM] The test reseeding's cost claim carries no figures

**Location:** `_lym/landing/summary.md#Tests`

**Issue:** Commit 2d12d7bd4's message says "the package costs less CPU for the same coverage".
The change description says "The aim is fewer command runs in a package near its CPU allowance".
PATTERN-test-speed, under "A package holds to its cost baseline", says a change that aims to make a package's tests cheaper states its aim and its result in the counts of `lym gate report`'s `package_costs`.
The rubric's "Claims of agreement or improvement" asks for figures too, and neither text gives any.
The reseeding itself is sound: every row and assertion of the old `stepLookupContract`, `stepRenderFailureWarning` and `stepAccount` cases is still asserted.
Each shared board's ids, handles and verb order still drive what each row names.
Only the claim lacks figures.

## Rejected

- lens:code-affected-set finding 2, that `refuseAgentTrustedLoginsWrite` should ask `stopclass.Decide`: the `vet-issue` row's `enforcedBy` is `enforcedByRoleIntake`, a text-enforced row, and only `enforcedByCode` rows bind Go sites to `Decide`. The neighbouring config rows `set-hub-wide-key` and `set-capacity` are text-enforced too, and `hubWriteRefusal` asks no `Decide` for them. The new guard is a stricter backstop that the record's "a run session or an agent cannot add a login" asks for, not a second copy of a code-enforced cell.
- lens:code-affected-set finding 1's part on `plugins/ly/skills/board/SKILL.md:286`: PATTERN-autonomy-table binds the orch's role text and the `board-policy` skill, which is a heddle entry (PATTERN-heddle-instructions). The `board` skill is a command's skill and is not bound.
- lens:code-scope finding 1's ask to revert commit 2d12d7bd4 as unrequested scope: the diff touches `internal/boardcli` (`cli.go`, `intake.go`, `doc.go`), so the package's time budget and cost baseline judge this change. Making the package cheaper with every row kept is an edit the traced change forces, not new scope. The figures it lacks are F2.

## Focus settled

- Write guard: `refuseAgentTrustedLoginsWrite` runs in `dispatch` before `setModule` for every `--layer`, for `--set` and `--unset`, and for the key and every entry under it. It refuses any strand name, the hub orch's included, and any process inside a tent. The editor and menu saves are unguarded, as `configcli/doc.go` states, because they need a terminal. No other `lym` route writes the board module. Not a defect.
- Trusted list source: `boardcli` loads through `hubboard.Config` with `fabricengine.ConfigDirs(layout)`, and the dobby loads through `boardengine.HubConfig` with `Dirs{Board}`. Since the key is Guard category, the local and machine layers cannot hold it, so both resolve the hub file's value. A board config load failure fails that listing, which `listIntake` logs once per episode and retries at the next interval. Not a defect.
- Verdict coverage: every `ReadIssue` and `ReadOpenIssues` caller in `boardcli/intake.go`, `boardcli/intakestart.go` and `beamcli/dobbyintake.go` reads through a `Repo` opened with the configured list, and the stored `Untrusted` verdicts come from those reads. `trusts` matches a listed login in any case, never trusts an empty author and keeps the token login's exact match. Not a defect.
- Texts: F1. The other texts agree with the code and with each other.
- Commit 2d12d7bd4: every row and assertion stays, and no shared state lets a row pass without exercising its name. Its claim of a saving is F2.
- Guard tests: the rows cover the orch's refusal and the operator's write, and clear `tenting.InsideEnv` so the host's tent does not decide them. The tent branch, `--unset` and an entry under the key have no row. The test-economy rule admits that, since a mistaken config write breaks no landing, data or record. Not a finding.
