```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches.

**Per change: the set I found**

| Change | Affected set | Covered |
|---|---|---|
| New verb `lint-limits` | `cli.go` lightweight switch and `AddCommand`; `verbActsOnWorktreeFiles`; `wiring_test.go`; the lint family and pair-hub tests; the overview verb list and prose; `loomcli/doc.go` | Yes |
| Same | `arm_seed_test.go:61-63`, which lists the other three lints as "never refuses" | Not listed. This is no finding: the verb takes the same path as those three, and an added row guards nothing critical. |
| `errNoGoModule` wrapping in `goModuleOf` | `changereach.go:211`, `redfirst.go` and `testcounts.go`; `redfirst_integration_test.go:122` asserts substrings that both survive | Yes |
| `TestCountRiseText` split from `TestCountFindingLine` | The rendered line is unchanged (same prefix, run and text), so `FindBudgetFindings`, `WithoutBudgetLines` and the `budgetdoc.go:70` reference still hold | Yes, except the `gateslot/doc.go` renderer list (finding 1) |
| `readTestCounts` and `onChainCommit` made free functions | Their only callers are in `testcounts.go`; the test count bullet in `PATTERN-gate-slot.md` names the right functions | Code yes, log text no (finding 2) |
| `//lym:help-cap` marker on `maxLongBytes` | `PATTERN-cli-cobra.md:27`, `helplint/doc.go`, `PATTERN-gate-slot.md:80`. `TestCLIForm_EveryCommand` calls `helplint.Lint(".")`, which reads only its own package directory, so the `//lym:guard` rule (`PATTERN-test-speed.md:170`) does not apply. | Yes |
| New package `internal/helplint` | Overview package table; package doc | Yes |
| Darn stencil, item 6 | Both darn step lists join this fragment. No existing rule is dropped or weakened. "Fix what either reports" does not conflict with a stated rise, because the finding's own way forward names `lym gate baseline raise` (`budgetrecord.go:194-197`), as does `darn-fragment-bug-entry.md:14`. | Yes |
| Other texts that name `lint-comments` (`burlerengine/prompt.go:409`, the gatefix bodies) | Their readers run the gate or act on a gate failure, and the entry asks only for the darn fragment | Not affected |
| Retro report preamble and `docs/research/README.md` | Both outcomes updated, and "other three" is the right count | Yes |
| Declared PATTERN changes | The directive declares none | Nothing to check |
| Commit message | One commit, no trailers. No PATTERN departure needs one. The entry adds a check and is not a bug fix, so no `Root-Cause:` is due. | Yes |

**Findings**

1. **NIT, `consistency`, `internal/gateslot/doc.go:269-273`.** The package doc names each renderer of the budget and test count lines, but not the new exported `TestCountRiseText`.
   - Its next sentence, "All open alike, and WithoutBudgetLines drops them", does not hold for this text, which carries no prefix.
   - Fix: add one sentence saying that `TestCountRiseText` renders the rise without a run or that prefix.
   - Evidence: `internal/gateslot/doc.go:271-272`; `internal/gateslot/budgetrecord.go:207-216`.

2. **NIT, `consistency`, `internal/gatecli/testcounts.go:141`.** Helpers now shared with `lym loom lint-limits` still log as "gate test: …", so a log line from the lint names a command that did not run.
   - The affected lines are `onChainCommit`'s warning, `parentMergeBase`'s "no parent branch to diff from" (`changereach.go:251`) and `originSlug`'s "the run record carries no slug" (`runparentlock.go:18`).
   - `originSlug`'s message is also wrong in substance here, since the lint writes no run record.
   - Only log readers are affected. The envelope is not.
   - Fix: word the messages for what was being read, not for the calling command.

I found nothing at MEDIUM or above in this lens.

**Tool calls (3 of 6)**

1. Searched for `lint-tiers`/`tierlint` and `//lym:` markers. My context held only the `lint-comments` references, not the sibling lint's full footprint or the marker docs.
2. Searched for callers and asserters of the changed gatecli and gateslot symbols and messages, and for texts about the help cap. My context lacked the tests that assert those messages.
3. Searched the darn step lists, the `baseline raise` mentions in the stencils and the retro proposal, then read the `gateslot/doc.go` renderer section, `arm_seed_test.go` rows and `testCountWayForward`. My context held none of these. It took two Bash calls, so the total is 4 of 6.

I created no throwaway repository.
