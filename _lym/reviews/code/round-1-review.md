---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:132
    summary: The Held by list of The grants still names TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore, a test the diff deletes.
    fix: "In pattern/PATTERN-tent-git-writes.md line 132, replace `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore` with `TestAgentPolicy_ATaskSessionInAHub`, keeping `in `internal/tenting/agentpolicy_hub_linux_test.go`.` after it. Its step ReadsTheHubAndWritesItsWorktreeAndIndexAlone now holds the update-ref refusal on both stores and the index write. No other file names any of the five removed tests."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The After column (133 processes, 131 git calls) is not traced to the tier2 farm call the Measure names; it equals the package's tier1 latest in lym gate report, while its tier2 latest on the farm host reads 271 and 265.
    fix: "Run `lym gate test --tier tier2 --host farm internal/tenting` on the branch tip, then read `lym gate report` package_costs for internal/tenting at tier 2, key `latest`, and put its processes and git_calls in the After column. Rewrite the line opening `After is one full run` to name that call. When the figures show no clear drop from 275 and 268, say so, as the entry's Scope asks for a fold that sheds little. Unverified: which tree the tier2 latest of 271 and 265, measured 2026-12-20T09:22:05 on septim during the darn-write call's guard step, was taken from."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The claim that the five tests skipped at the same point before rests on a baseline whose recorded host is neve, the machine where the summary says the flow runs in full, so before and after may not measure the same case.
    fix: "In _lym/landing/summary.md, drop the clause `just as each of the five tests skipped at the same point before` unless a lym verb shows that the tier2 baseline's counts came from a host lacking the Landlock ABI. In its place, state that `lym gate report` gives the baseline's cpu_seconds under host neve and does not name the host of its counts. Unverified: the host of the baseline counts, which counts_lowered_by 51cb1e87d names only by commit."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The sentence giving 138 processes and 136 git calls reports a call on this machine, which the entry's Measure rules out.
    fix: "In _lym/landing/summary.md, delete the sentence `On this machine the flow alone, run in full, started 138 processes and 136 git calls.` Keep the To check by hand bullet that says the flow passed in full on this machine, since it is a pass record and no figure of the Measure."
---

### [MEDIUM] PATTERN background names a deleted test

**Location:** `pattern/PATTERN-tent-git-writes.md:132`

**Issue:** The rule under The grants lists `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore` among the tests that hold it.
The diff folds that test into a step of `TestAgentPolicy_ATaskSessionInAHub`, so the reference points at nothing.
No guard test checks Held by names, so the gate passed with it stale.

### [MEDIUM] After figures not taken from the call the Measure names

**Location:** `_lym/landing/summary.md`

**Issue:** The entry's Measure asks for the after figures from one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip.
The summary describes the after run only as one full run on a machine without the Landlock ABI.
In `lym gate report`, 133 and 131 match the tier 1 `latest` (septim, 09:14:31, darn-write call).
The tier 2 `latest` on septim, measured at 09:22:05 after the tip commit at 09:10:38, reads 271 and 265, close to the 275 and 268 baseline.
The clear drop the summary claims is therefore not shown by the measure the entry names.

### [MEDIUM] Before and after may measure different cases

**Location:** `_lym/landing/summary.md`

**Issue:** The summary says the flow skips on the after host, just as each of the five tests skipped at the same point before.
That holds only if the baseline counts came from a host that skips too.
The tier 2 baseline's cpu_seconds is keyed `neve`, and the summary says the flow runs in full on this machine, Neve.
A full run starts more processes than a run that skips after setup, so the comparison may cross a set-up difference that the summary denies.

### [LOW] Figure from a call on this machine

**Location:** `_lym/landing/summary.md`

**Issue:** The entry's Measure ends with "No base checkout and no call on this machine."
The summary still reports 138 processes and 136 git calls from a run of the flow on this machine, a figure no lym verb in this review could confirm.

## Rejected

- Focus 3, state carried between steps: not a defect. Step 2's `t.Setenv` calls are restored at its subtest's end. The go row only sets start environment variables (`internal/tenting/agentcache.go:86-115`), not grants. The `.bashrc` step runs last. The probe removes `absent.txt`. The file `tracked.txt` committed and unstaged in step 1 touches no later probe.
- Focus 4, rules kept: not a defect. Every assertion of the five deleted tests is present in a step, and every doc comment's reasoning moves to a comment above its step. The old index test's lack of a sibling pair and the old tests' lack of a language row showed no rule that the new fixture hides.
- The top-level test count of 29 before and 25 after matches the package's `func Test` declarations at base and tip, less `TestMain`.
