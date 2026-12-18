---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The parent ruled option (b) with keysPerCase at 60, and docs/research/reed/typing-lag/typinglag_linux_test.go:35 still reads `keysPerCase = 200`; the range's commits after the ruling (354de1c9b) touch only the childStarts comment, so the ruled change is not yet built."
  - id: F2
    status: open
    answer: "The parent's ruling accepts the 2 s bound as it stands and the code at line 479 is unchanged, which matches it; but the finding is held by the parent and no Added after Discussion entry settles it, so by the round's rules it is carried, not resolved."
  - id: F3
    status: resolved
    answer: "Line 128 now reads `// childStarts counts the processes the server started during the case, as sampling saw them.` and no other comment in the package names status jobs; the only remaining status mention, line 611, says each reed case draws the bar as reed pins it."
  - id: F4
    status: resolved
    answer: "_lym/landing/summary.md:35 now reads `**Blast radius:** landing`, which names what a failure of the test in the finalize gate stops."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: docs/research/reed/typing-lag/typinglag_linux_test.go:35
    summary: The finalize marker still puts a package of about 100 s into finalize's tier 2, past PATTERN-test-speed's 60 s default budget, because keysPerCase is still 200 and the parent's ruled cut to 60 has not been made.
    fix: "Per the parent's ruling (\"Option (b), with keysPerCase lowered to 60 rather than 80 so the package stays well under the 60 s budget: the fixer lowers keysPerCase in docs/research/reed/typing-lag/typinglag_linux_test.go and proves it with a tier 2 gate run of that one package.\"): in docs/research/reed/typing-lag/typinglag_linux_test.go:35 change `keysPerCase = 200` to `keysPerCase = 60`. sampleKey (keysPerCase/2) and the fail bound keysPerCase/10 at line 479 derive from it and need no edit. Then run `lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v` and confirm the package's run time is under 60 s. In _lym/landing/summary.md, replace the `## To check by hand` claim that the rewritten test has not been run with the run's result, and add a line under `## What changes` saying each case now types 60 keys, so new runs are not comparable with report.md's 200-key figures. Unverified: that 60 keys lands under 60 s; the round-1 run measured about 7.5 s per 200-key case over about 12 cases, which scales to roughly 30 s plus fixed setup, but only the tier 2 run settles it."
  - id: F2
    carries: F2
    severity: MEDIUM
    class: decision
    location: docs/research/reed/typing-lag/typinglag_linux_test.go:479
    summary: At finalize the test fails when more than a tenth of its keys miss a 2 s echo, a real-time bound PATTERN-test-speed forbids where a loaded machine can reach it; the parent's ruling accepts it, but no added entry records that settlement.
    fix: "Leave line 479 as it is and defer the finding to the run's parent. The parent ruled: \"Accept the 2 s per-key echo bound with its one-tenth miss allowance as it stands.\" The two choices stay (a) accept the bound, as ruled, which closes the finding once the parent's call is on the record in the form the round reads, or (b) change the fail condition at line 479 to `len(r.latencies) == 0` alone, which widens an existing limit and needs a `Loosened-Check:` trailer with a measured cause that no measurement on the branch yet gives."
---

### [BLOCKING] keysPerCase not lowered as the parent ruled, so the package stays past the finalize budget

**Location:** `docs/research/reed/typing-lag/typinglag_linux_test.go:35`

**Issue:** The diff adds `finalize` to the test's `//lym:only` marker (line 621), so finalize's tier 2 runs the package.
The round-1 run took 97.3 to 100.2 s, past the 60 s default package budget, and the package has no exempt entry.
The parent ruled option (b) with `keysPerCase` cut to 60, but line 35 still reads `keysPerCase = 200`;
the only commit after round 1, `354de1c9b`, changes the `childStarts` comment alone.
The change description's `## To check by hand` still says the rewritten test has not been run, so no figure shows the package within budget.

### [MEDIUM] The 2 s echo bound at finalize: accepted by ruling, held for the parent's record

**Location:** `docs/research/reed/typing-lag/typinglag_linux_test.go:479`

**Issue:** `measureTyping` fails the test when `r.timeouts > keysPerCase/10`, each timeout a key not echoed within `keyTimeout` (2 s).
PATTERN-test-speed's "Time is injectable" section forbids comparing a measured real time to a bound a loaded machine can reach,
and the test now runs in finalize beside other packages.
The study's p99 echo times of 90 to 900 ms at load 11 to 56 put the bound well above what load added there, which is the parent's ruling's ground.
The code matches the ruling and no commit in the range loosens the bound, so no `Loosened-Check:` trailer is owed.
The finding stays open only because it is held by the parent and no `Added after Discussion` entry settles it; the round's rules resolve a held finding by such an entry alone.

## Focus verdicts

- Finalize marker and package budget: not within budget and no exemption; carried as F1 with the ruled fix.
- `measureTyping` 2 s bound: reachable only under load far past the study's measured worst; the code is unchanged and needs no `Loosened-Check:` trailer; carried as F2 for the parent's record.
- Comments near `childStarts`: none still describes reed's bar as running status jobs; F3 resolved.
- Blast radius line: `landing` names what a failure of the test at the finalize gate stops; F4 resolved.
