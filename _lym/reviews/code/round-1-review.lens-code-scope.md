```yaml
lens: code-scope
outcome: reported
```

My lens: trace each change in the diff to the decisions in the record (code-scope).

**Per change:**
- **Change 1: the new report `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md` (the whole diff).** It traces to:
  - the added entry "Diagnose and report only; change no lym code";
  - the added entry "No bug fixed: this run diagnoses and reports only", which names this exact path;
  - the Goal's diagnosis points: reproduce as `lymfarm-run` under the runner, then without its sandbox, and read the signal and `dmesg`.
  - Nothing else is in the diff. No code or test file changed (diff piece, line 1).

**Per decision:**
- **Goal, Seen / Operator decision (diagnose now, over SSH):** built by change 1. The Method section names SSH to Septim (report line 32).
- **Goal, Work, reach Septim and leave the farm's tmux session and `lymfarm` alone:** built by change 1, report line 49.
- **Goal, Work, reproduce the way the runner runs it, then without each part:** built by change 1.
  - Runner mode and plain mode are at report lines 37–46.
  - The plain mode strips the namespaces, masks, filter and drop together instead of one at a time. Since the failure also occurs in plain mode, that is enough to rule the sandbox out (runs 3 and 9 against runs 2 and 8).
  - No `strace` or audit-line reading is reported. Plain mode makes that moot, so I raise no finding.
- **Goal, Work, read the signal and `dmesg`:** built by change 1, section "The kernel's fatal-signal lines" (report lines 115–126).
- **Goal, Work, fix the cause, add a test, prove the fix:** dropped by both added entries. The diff correctly makes no fix and adds no test. The report proposes the fix the second entry names: `SHELL` and `LANG=C.UTF-8` in the runner's base environment (report lines 146–153).
- **Goal, Work, run samplers in the background:** this is a process rule, and nothing in the diff bears on it.
- **Goal, Cap, at most 20 single-test runs:** the report lists 12 (report lines 52–64), within the cap. The cap on package runs and the gate call was dropped by the first added entry, and the report records that no whole package ran (line 142).
- **Added entry "Diagnose and report only":** built by change 1. The report names the cause (lines 19–24), the evidence (the run table and the manual checks) and the proposed fix (lines 144–160).
- **Added entry "No bug fixed":** built by change 1. The path matches, there is no code or test change, and the fix is left to a later task.

**Findings:** none. No change lacks a decision, and every decision still in force is built.

Tool calls: none; the inherited context held the diff, the decision record and the commit log. I created no throwaway repositories.
