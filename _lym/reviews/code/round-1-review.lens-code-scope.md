```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and report changes with no trace and goal points with no change.

**Decisions (the board entry's Goal; the record has no `Added after Discussion` entries)**
- **G1:** a hub config key, such as `board.intake_trusted_logins`, lists further GitHub logins that intake trusts.
- **G2:** an issue whose author and commenters are all the token's account or a listed login is imported with no vetting. Any other account still waits for vetting.
- **G3:** only the operator sets the key. A run session or an agent cannot add a login.
- **G4 (operator decision):** issues from the operator's work account are always taken in.

**Changes → decision**
- **C1, the key itself → G1.** `boardengine/config.go` adds the `IntakeTrustedLogins` field, `IntakeTrustedLoginsKey` and the spec entry. Also `boardengine/template.yaml` and `boardengine/keynames.go` `intakeTrustedLoginsName`.
- **C2, the trust verdict and its callers → G2.** `hubissues.go` changes `Open`/`New` to take the trusted logins and adds `trusts`/`untrusted`. `boardcli/cli.go:75` and `beamcli/dobbyintake.go:85-89` pass the list in.
- **C3, the write guard → G3.** `configcli/hubwide.go` adds `refuseAgentTrustedLoginsWrite`, and `configcli/configcli.go` calls it in `dispatch`. `configcli/doc.go` gets a paragraph.
- **C4, Guard category for the key → G3.** It closes the local and machine layers.
- **C5, the `vet-issue` row covers the key → G3.** `stopclass/actions.go` gets the row text and `KeyIntakeTrustedLogins`, `hubgeom/autonomytable.go` the key map entry, and the rendered `docs/overview.md` row follows.
- **C6, wording of who is trusted → forced by C1–C3.** Covers `contracts/orchrole/role-intake.md` (which also builds G4: it tells the operator to list their own account), `contracts/stencils/beam/beam-template-intake.md` and `docs/overview.md`. Also `plugins/ly/skills/board/SKILL.md`, the help texts in `boardcli/intake.go`, and the doc files of `boardcli`, `boardengine`, `hubissues` and `dobbyengine`. Also the `dobbyengine/template.yaml` comment, the `WaitsForVetting` refusal, and the comments on `Untrusted`, `OutsiderText` and `ListedIssue.Untrusted`.
- **C7, tests of C1–C3 → forced.** New rows in `hubissues_test.go`, an assertion in `boardengine/config_test.go`, a row in `template_test.go`, and two guard rows plus the `tenting.InsideEnv` reset in `configcli_integration_test.go`.
- **C8, commit d9b2b61 → forced.** It deletes one comment line in `boardcli/cli.go` to bring the file back within its file-length ratchet entry (PATTERN-file-length). C1/C2 had grown the file.
- **C9, commit 2d12d7bd4 → none shown.** It reseeds and shares boards in `TestCLI` (`boardcli/cli_test.go`, `account_test.go`, `verbs_test.go`). The diff adds no boardcli tests, so no goal point asks for this. The message and summary give a CPU reason ("a package near its CPU allowance") but no gate finding showing the change was forced.

**Decision → changes**
- G1: C1 (plus C6, C7).
- G2: C2 (plus C6, C7).
- G3: C3, C4, C5 (plus C6, C7).
- G4: met by C1 + C2 once the operator lists the account; C6's role text tells the orch how.
- Every goal point has a change that builds it.

**Findings**
1. **MEDIUM · scope** — `internal/boardcli/cli_test.go` (`stepLookupContract`, `stepRenderFailureWarning`), `internal/boardcli/account_test.go` (`stepAccount`), `internal/boardcli/verbs_test.go`.
   - **Summary:** commit 2d12d7bd4 restructures `TestCLI`'s seeding and board sharing (146 lines added, 276 deleted across three test files). No goal point asks for it, and the range shows nothing that forced it. Its only justification is a package "near its CPU allowance", with no gate cost or budget finding and no figures.
   - **Evidence:** `git show --stat 2d12d7bd4`; commit message "Every row and assertion stays, so the package costs less CPU for the same coverage."; `_lym/landing/summary.md` Tests section "The aim is fewer command runs in a package near its CPU allowance".
   - **Fix:** either revert the commit, or show it was forced. Name in a commit message of the range the gate's cost or budget finding on `internal/boardcli` that this change's touch of the package triggered, with the package's `package_costs` counts before and after from `lym gate report`.

Tool calls:
- `git show --stat` of d9b2b61 and 2d12d7bd4 plus `git show d9b2b61`: the diff pieces merge all commits, so my context did not show which commit carried which hunks or what the ratchet fix removed.

No throwaway repositories created.
