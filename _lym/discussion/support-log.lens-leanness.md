```yaml
lens: leanness
outcome: reported
```

I reviewed the decision record and support log for content to move or cut.

**Findings**

1. MEDIUM — D1, D5, D8, D9 and D10: rationale text that only restates the rule belongs in the support log.
   - D8's rationale ("replacing every standing fake ... pushes flows to tier1 ... crosses into entries this task does not own") repeats Rejected alternatives almost word for word.
   - D1's last two sentences about a core package needing a PATTERN entry repeat the core-package rejected alternative.
   - Completeness test: D1's decision line ("in the same package") and D8's Bound line hold the requirements. The deliberation can move out with no loss.

2. MEDIUM — Constraints: the two 2026-12-19 measurement bullets (git calls, sleep seconds, test and line counts) are baseline data, not constraints.
   - D10 already says the before figures come from the merge base.
   - D5's criterion and D9 need two numbers: battencli's 5462 git calls and dobbyengine's 3 seconds of sleep.
   - Keep those two figures inline in D5 and D9. Move the rest to the support log's Turn 1. Otherwise they can disagree with the merge-base figures D10 asks for.

3. LOW — Constraints: the bullet on the `dobby-pass-wave-followup-a0c69b` and `dobby-pass-pause-followup-ed4690` dependencies asks the plan writer for nothing. It is board context, so it belongs in the support log.

4. LOW — Auto-mode assumptions repeat four things already decided in D1, D2 and D8 (in-package rules, battencli's rig, standing fakes, inventory tables). Only "no cap test" is new. Cut the section to a pointer to the ledger, keeping the cap-test line.

5. LOW — Scope "Out" repeats the decisions:
   - "A new core package" repeats D1.
   - "A new cap or guard test" repeats the auto-mode assumption.
   - "The tables of the stand-in inventory" repeats D8.
   One statement each is enough.

6. LOW — Notes for the plan writer: the third note (check the tier-purity scan when a file goes from tier1 to tier0) restates `PATTERN-test-speed` enforcement the gate already runs. It can be cut.

7. LOW — Open risks: the first risk (a deleted test may pin a behaviour no row reaches) is already handled by D6, whose card names the clause, and by the D6/D7 review criterion. It is a mitigation the record already prescribes rather than an open risk, so it can be cut.

8. LOW, not leanness — D4's criterion names `tiergate.Require(t, 0)` in backticks. The citation check may parse it as a qualified symbol with arguments. Spelling it "opens with the tier0 `tiergate.Require`" is safer.

9. LOW, not leanness — D2's criterion ("no other `_test.go` file ... declares a harness or fake type") may be too strict for battencli. Its tier0 files keep pure tables plus the D7 guards, and `wire_seams_test.go`'s guard declares an `intentionallyNil` map. Should the criterion exempt the guard files?

I made no further tool calls.
