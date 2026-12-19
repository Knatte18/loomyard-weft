# Card 13 — reedcli-tented-and-validator-tables

**Create:**
- `plan:internal/reedcli#tentedRemoveFlagRefusal` -> `func tentedRemoveFlagRefusal(recursive, detach bool) error`
- `plan:internal/reedcli#TestTentedRefusals` -> `func TestTentedRefusals(t *testing.T)`
- `plan:internal/reedcli#TestValidateVerbFlags` -> `func TestValidateVerbFlags(t *testing.T)`

**Edit:**
- `internal/reedcli#reedCLI.tentedRemoveRefusal`
- `internal/reedcli#TestCommand_Switch_RefusesBadFlagsAndNeedsNoRepository`

**Delete:**
- `internal/reedcli#TestValidateButtonFlags`

**Uses:**
- `internal/reedcli#tentedRefusedVerbs`
- `internal/reedcli#tentedRefusal`
- `internal/reedcli#validateSwitchFlags`
- `internal/reedcli#validateFollowFlags`
- `internal/reedcli#validateButtonFlags`
- `internal/reedcli/doc.go`

**Intent:**
D3's tented refusals get one table, and the follow and switch flag validators join the validator table.

`reedCLI.tentedRemoveRefusal` reads `c.tentedReed`, a `shuttleengines.Reed` a tier0 test could set only through a hand-built stand-in of another module,
which `PATTERN-test-stand-ins` refuses.
So its flag rule moves into `tentedRemoveFlagRefusal`: `--recursive` is refused first, then `--detach`, each wrapping `shuttleengine.ErrNoBrokerRequest` with today's wording;
no flag is allowed.
The method keeps its nil check of `c.tentedReed` and asks the function.
No sentinel is added (D3); no refusal's wording changes.

`TestTentedRefusals` (tier0, `t.Parallel`) asserts refused or allowed per verb and flag set:
for every subcommand of `Command()`, refused exactly when its name is in a literal list of the refused verbs
(`attach`, `window`, `follow`, `place-window`, `arm-window`, `retile`, `switch`, `detach`, `up`, `down`, `add`, `resume`, `watchdog`, `button`),
so a verb added to the tree without a decision fails it;
and `tentedRemoveFlagRefusal` rows for no flag, `--recursive`, `--detach` and both, refused by `errors.Is` on `shuttleengine.ErrNoBrokerRequest`.
The table decides refused or allowed per verb and flag set, as D3 asks; it does not reach the tented pre-run's refusal at `cli.go:207` or the remove wiring at `remove.go:160`, and claims neither.

`TestValidateVerbFlags` (tier0, `t.Parallel`) replaces `TestValidateButtonFlags`, keeping its four rows,
and adds rows calling `validateSwitchFlags` (neither direction, both directions, missing socket, missing client, missing tmux, a valid call)
and `validateFollowFlags` (missing socket, missing session, missing tmux, a valid call).
Every row, the four carried from `TestValidateButtonFlags` included, asserts only refused or allowed, the error nil or not, with no message literal (D7).
Each refusal row carries exactly one defect, so that removing its check turns the row to allowed.
The commit message records each narrowed check in a `Loosened-Check:` trailer line:
`TestValidateButtonFlags`'s two refusal messages, and the switch and follow substring checks this card drops from the command test below.
`TestCommand_Switch_RefusesBadFlagsAndNeedsNoRepository` drops every switch and follow row, as D3 asks;
its button rows and its success row stay and keep proving that a verb on the pre-run's skip list runs outside a repository (`cli.go:212`).
The plan tier0 budget: the two tables add about 0.05 seconds, and the dropped rows each ran a whole command, so the card cuts tier0 time.

**ImpactSummary:** one reedcli method delegates its flag rule to a new pure function with unchanged wording; two tier0 tests change and one is replaced.

**Commit:** 13: reedcli: table the tented refusals and every verb's flag checks
