```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff, read-only.

**List: function or branch, case run, result**

1. `template.yaml`, `solid` and `wide` `darn` and `sampler` values: 2/3 and 3/4. Each hard cap is at least its budget, so the hard-cap-below-budget check in `withRiskBudget` passes. The one-above rule holds. Correct.
2. `configcli_integration_test.go`, planted older template:
   - The `lightDarn` replace hits only `light`'s block. `speed` is 0/1, and `docs`, `research` and `driver` open with a `darn:` module line.
   - `solidDarn` (2/3) then matches only `solid`'s block, for both the base and the planted file.
   - Correct.
3. Same file, expected reconcile lines:
   - File hard cap 4 equals base 4 and the template holds 3, so it reads `updated 4 -> 3`.
   - File budget 5, base 3 and template 2 give `differs: file 5, template 2`.
   - `reviewer_fan` is still the only removed key.
   - Correct.
4. `ensure_integration_test.go`, `solidDarnBase` to `solidDarnTuned` replace (boundary case): `solidDarnBase` (3/4) is now byte-identical to `wide`'s real `darn` block. The replace has count 1 and `solid` comes before `wide`, so it tunes `solid` alone. Correct.
5. Same file, assertions after the walk:
   - `solidDarnFollowed` (5/3) appears nowhere else.
   - The check that the file contains `lightDarn` can now be met only by `light`'s block. Before, `solid`'s identical template text could look the same.
   - Correct.
6. `wiringRiskBudgetFollowsTheChange`: low risk gives 0/1, high risk 3/4 and a fallback the layered 2/3. The three pairs are distinct, so each outcome is told apart. Correct.
7. `wiringRiskBudgetReachesEveryReader`, wired segment: the profile gives 3/4 and the layer gives 2/9, so both values are told apart. Correct.
8. Same function, `circling continue` at the cap:
   - The latest round is 4 and the hard cap is 4, so `4 >= 4` with a pending budget escalation refuses and names cap 4 and the `wide.darn` route.
   - A reader that skips the profile sees cap 9, `4 >= 9` is false, and the test fails as intended.
   - Correct.
9. Same function, write-loop failure: `writeTestFile` calls `t.Fatal` on any error, so none is swallowed. The extra round files stay in the shared hub copy. The one later step on that copy wires the landing and reads the task branch, and asserts nothing about rounds. Correct.
10. `TestTemplateLadder`: `darnCode` 2 and 3 expect 2/3 and 3/4 for `darn` and `sampler`, matching the template. `code` stays 1 for `tapestry` and `arras`. Correct.

I traced these by reading and ran no test.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls (1):**
- Read `internal/loomcli/wiringfamily_pairhub_test.go:285-328` and searched for the round and cap readers `circling.go` calls. My context lacked the steps that share the hub copy with the changed test, and the wiring of `latestRound` and `grantedHardCap`.
