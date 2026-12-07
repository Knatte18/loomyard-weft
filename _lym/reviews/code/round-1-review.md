---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: docs/research/reed/typing-lag/report.md:137
    summary: The live hub's server is said to parse 7 MB/s of pane output in 2.5 million reads, but those figures are rchar and syscr, which count reaped children's I/O, as the report says itself; the pane writes it names add up to about 4.1 MB/s.
    fix: "In report.md's 'Pane output' bullet (line 137), say that the 125 MB, the 7 MB/s and the 2.5 million read calls are the server's read counters, and that they include the reads of every child the server reaped in that window, as the Results section's 'The mouse, the sessions, the jobs' bullet explains. Name the panes' own output as the three sessions' 3.0, 0.84 and 0.28 MB/s, about 4.1 MB/s. In the Verdict (line 35), replace 'parsing 7 MB/s of its panes' output' with the pane-output figure, about 4 MB/s, or with 'reading 7 MB/s, about 4 MB/s of it its panes' output'. Make the same change to the third Findings bullet of _lym/landing/summary.md (line 21). Unverified: how the three per-session rates were read; the report does not say, so the fixer keeps them as the report gives them."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/reed/typing-lag/report.md:34
    summary: The Verdict states 'The lag comes from the hub's tmux server, which is short of CPU' as established, yet no echo time was measured through the live hub's server and the cgroup share was never varied. The study's own plain server sat outside the hub's scope and still reached a p99 of 216 ms at load 42 to 50, so the scope explanation for the operator's lag-free plain test is untested.
    fix: "In report.md's Verdict (lines 34 to 43), open the paragraph with what was measured and what is inferred. Measured: busy sibling panes raise a key's p99 in plain and reed alike; the live server waited on the run queue a third of its wall time and shares a default-weight scope with 1.8 cores of lym work. Inferred and not measured: that this wait causes the lag the operator feels, and that the shared scope explains why the operator's plain tmux did not lag. Reword 'The lag comes from' to a claim at that strength, such as 'The measurements point to'. Add a sentence that the test's plain server, outside the hub's scope, reached p99s of 175 to 216 ms at load 42 to 50 (plain_2 in the last call), so load alone gives plain tmux long tails too. Make the matching change to the third Findings bullet of _lym/landing/summary.md, whose framing follows the Verdict. Leave the commit messages; they are not rewritten."
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:55
    summary: "The change description says the busy cases match the live hub's output rate (3 MB/s against the 7 MB/s it quotes), and it counts repeats for the first five cases ('six times') but measurements for the busy ones ('four times')."
    fix: "In _lym/landing/summary.md's 'Cases beyond the four asked for' bullet, replace 'The busy cases match the output rate measured on the live hub's server' with a statement that the four busy windows write about 3 MB/s together, close to the busiest live session's 3.0 MB/s and below the live server's total. In the 'Repeats' bullet, use the report's units: six repeats, 12 measurements, of the first five cases; two repeats, 4 measurements, of the busy cases."
  - id: F4
    severity: LOW
    class: design
    location: docs/research/reed/typing-lag/report.md:114
    summary: Nothing records that reed_mouse_off reached the attached client. The mode changes its apply causes fall in the settle drain, before measureTyping resets the terminal's raw bytes, so the case logs modes [] and the logs never show ?1000l, ?1002l or ?1006l reaching the outer terminal.
    fix: "Add one sentence to report.md's 'The mouse, the sessions, the jobs' bullet: the stand-in sends no mouse report in any case, so reed_mouse_off measures only the server's side of the mouse option, and the test does not log the mode changes the option sends to the client. Optionally, in typinglag_linux_test.go's variant loop (the line after variant.apply()), log privateModes of the bytes reed.drainFor(settleTime) reads, so a later run shows each variant's mode changes. That logging change alters no measured case, so no figure needs re-measuring."
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/reed/typing-lag/report.md:152
    summary: "The server's scope, 'tab(3037).scope', sits inside 'app-org.kde.konsole-3016.scope', so the one share among app.slice's scopes belongs to the Konsole scope. The server's tab scope then shares that further with the Konsole scope's other children."
    fix: "In report.md's 'The agents' scopes' bullet (lines 151 to 153), say that the Konsole scope holding the server's tab scope gets one share among the 59 children of app.slice, and that the server's tab scope splits that share with the Konsole scope's other tabs, competing inside it with 1.8 cores of lym work. Unverified: whether the Konsole scope held other tab scopes during the study; the report does not list them, so word it as 'with any other tab of that Konsole'."
  - id: F6
    severity: NIT
    class: consistency
    location: docs/research/reed/typing-lag/report.md:32
    summary: "The Verdict gives plain tmux 1071 bytes per echo, but the Results table and the 'What the terminal sees' bullet give 1070 for every case. In the logs, plain_1 is 1071 in all six repeats and plain_2 is 1070."
    fix: "In report.md line 32, say that a key's echo was 1070 bytes under reed and 1070 to 1071 under plain tmux. In the 'What the terminal sees' bullet (line 123), change 'the same 1070 bytes in every case' to '1070 bytes in every case but plain tmux's first case each call, at 1071'. Make the same change to the matching line of _lym/landing/summary.md (line 17)."
---

### [MEDIUM] The live server's 7 MB/s read rate is read as pane output

**Location:** docs/research/reed/typing-lag/report.md:137

**Issue:** The 'Pane output' bullet and the Verdict give the hub server's 125 MB in 17 s, 2.5 million reads at about 50 bytes each, as pane output the server parses.
Those are `/proc/<pid>/io` counters, and the Results section says Linux adds a reaped child's reads to its parent's counters.
In the study itself the status jobs alone added 0.5 to 1.3 MB/s to the server's rchar (run5: reed 581 to 1219 kB/s, reed_no_jobs 24 to 138 kB/s).
The panes' own output, as the same bullet gives it, is 3.0 + 0.84 + 0.28 ≈ 4.1 MB/s, with every other pane under 1 kB/s, so about 3 MB/s of the 7 is not pane output.
The 26 % CPU figure stands on its own, from schedstat, but the claim that it goes to 7 MB/s of pane output does not.

### [MEDIUM] The Verdict's cause is stated more strongly than the study measured it

**Location:** docs/research/reed/typing-lag/report.md:34

**Issue:** The study measured three things.
No reed option shows an effect against plain; busy hidden panes raise the p99 in both; the live server waits on the run queue and shares a default-weight scope with lym work.
It measured no key's echo through the live hub's server, and it never ran a server alone in a scope or at a raised weight.
The study's own plain tmux ran outside the hub's scope and had p99s of 216 ms (load 42) and 175 ms (load 43) in the last call.
That cuts against the scope as the reason the operator's plain tmux felt fine.
The Results section says the busy-pane delay comes from tmux parsing every pane's output on one thread, which a CPU weight does not remove; The fix to make concedes as much ('The server's own parse load stays').
The Goal asks the report to name the case, the option and the fix, and the report answers that no option adds lag; that answer is supported.
The cause and fix that follow are a hypothesis, and the Verdict should read as one.

### [LOW] The change description says the busy cases match the live rate, and it mixes repeat and measurement counts

**Location:** _lym/landing/summary.md:55

**Issue:** The busy windows write about 3 MB/s (the report says so, and plain_busy's server read 1.5 to 2.9 MB/s), against 7 MB/s quoted for the live server, so 'match' does not hold.
'Each case ran six times… the busy cases… ran four times' counts repeats in one clause and measurements in the other.
The report and table give 6 repeats, n=12, and 2 repeats, n=4.

### [LOW] reed_mouse_off never shows the mode change reaching the client

**Location:** docs/research/reed/typing-lag/report.md:114

**Issue:** `variant.apply()` runs before `reed.drainFor(settleTime)`, and `measureTyping` resets `terminal.raw` after that drain.
Any `?1000l`/`?1002l`/`?1006l` tmux sends on `set-option -g mouse off` is drained unlogged, and run5 logs `modes []` for both reed_mouse_off measurements.
`mouse` is set only globally (`internal/reedengine/lifecycle.go:620`), so tmux most likely applied the change.
But the stand-in sends no mouse input, so the case can only show the option's server-side cost, and the report does not say so.

### [LOW] The CPU share is credited to the server's tab scope, not to its parent Konsole scope

**Location:** docs/research/reed/typing-lag/report.md:152

**Issue:** The cgroup path the report quotes nests `tab(3037).scope` inside `app-org.kde.konsole-3016.scope`.
Under cgroup v2 weights, the share among app.slice's children goes to the Konsole scope, and the tab scope competes inside it.
The conclusion that the server competes at default weight with lym work holds; the 'one share among the 59 scopes' wording names the wrong level.

### [NIT] The plain echo byte count differs between the Verdict and the Results

**Location:** docs/research/reed/typing-lag/report.md:32

**Issue:** The Verdict gives 1070 against 1071, while the table and the 'What the terminal sees' bullet give 1070 for every case.
The logs show plain_1 at 1071 in all six repeats and plain_2 at 1070; the table's 1070 is Python rounding the median 1070.5 to even.

## Rejected

- The Results table: recomputed with the run's own `summary.py` over the three counted calls' logs, it matches cell for cell.
  The busy CPU (1.24 to 1.94 s), busy p99 (88.9 to 895 ms), child starts (3 to 15) and read rates also match the logs.
  All 68 logged cases echoed 200 of 200 keys, so the timeout paths never ran.
- The first five cases mix two test versions: the first two calls ran `14519173f` and the last ran `50cb9300b`.
  Between them the measurement code changed only by the read-rate counter and the busy cases, so the measured case is the same.
- Drift balance: the logs show the palindrome order (plain, reed variants forward then reversed, plain after `reed down`) in every repeat, as the test doc and report say.
- The `mouse` and `status-format[0..2]` options are set only with `-g` in reedengine (`lifecycle.go:620`, `windowsize.go:67-69`), so the global changes the variants make are the ones in force.
- `processCPU`'s field index (utime at 11 after the command name) and the USER_HZ constant are correct.
  The rchar explanation of reaped children holds for Linux, where the reaped child's I/O is added to the parent's signal accounting.
- The token scheme: every letter changes each key, tokens are upper case and typed keys lower case, and the stripper keeps state across reads, so a partial or split redraw cannot complete a token early.
- The fix's premise: `internal/proc/processscope_linux.go:226-230` builds `StartTransientUnit` with a `CPUWeight` property already, so the route the report names exists.
- Commit `10ae7e112` exists, dated 2026-11-23, and introduced the memory-capped pane scopes, as cited.
- The preamble and index entry follow PATTERN-research-preamble.
  The `tiergate.Require(t, 2)` plus `//lym:only darn-write` pairing matches the sibling `tmux-control-mode-probe` study.
  The package's over-budget run time is the gate's own budget finding and not this review's subject.
- The Goal's cases (1) to (4), the per-call load and the change-log reading are all present.
  The report's answer that no option adds the lag is supported by the measurements.
- The goroutine `countChildStarts` leaks if `measureTyping` fails on a key write before `close(stopSampling)`; the process exits right after, so this is not raised.
