---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:557
    summary: No test row covers the card gate's guard step taking the guard tests of a tier that a kept listed tier covers, the "or they cover" half of guardTiers built by runTiers in computeScope.
    fix: "In the subtest that opens at scopes_integration_test.go:543, after writeCardKeys(true) and the --gate batch call at :557, edit a file of the pair so the call gets a tree of its own (as the subtest at :991 does with lib/lib.go), then add f.wantArgs(t, f.gate(t, f.pair, nil, \"--gate\", \"card\", \"--card\", \"1\"), ...) expecting the tier1 runs over ./lib and . followed by the tier0 guard group []string{\"./consumer\", \"./guardpkg\", \"-run\", \"^(TestConsumerTierZeroGuard|TestGuard)$\"} and the tier1 guard group []string{\"./consumer\", \"-run\", \"^(TestConsumerGuard)$\"}. Unverified: the exact tier1 run arguments and the order of the guard groups under the covering config; take them from a run of the new row, and confirm the row fails when runTiers(cfg, keptTiers(cfg, request)) at scope.go:283 is replaced by keptTiers(cfg, request)."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-body-implementer.md:122
    summary: The card-gate passage now sends a guard failure to the batch gate section's guard-test fix rule and says to fix it in the card's own change, but that rule still speaks only of the batch gate's runs and a ` (fix)` commit of the card that caused it.
    fix: "Rewrite the batch gate section's guard rule at webster-body-implementer.md:122-125 so it covers both gates: a //lym:guard test that fails at a card gate is fixed in that card's own change before its commit, and one that fails at the batch gate is fixed in a ` (fix)` commit of the card that caused it, as step 6 names. Keep the rest of the rule unchanged: fix the code that broke the guard where that is the right fix, change a pinned set or an allowlist only when the pin itself must move, and change only a file the guard test's failure names, the first sanctioned deviation in step 2's rule."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: pattern/PATTERN-test-speed.md:136
    summary: "The new bullet sets a general placement rule for every whole-repository scan that enforces one package's rule (never in cmd/lym), which the board entry does not ask for; the one fact it needs, where the fslink scan lives and why, is already stated in PATTERN-lym-files."
    fix: "Delete the two-line bullet at pattern/PATTERN-test-speed.md:136-137 that opens \"A whole-repository source scan that enforces one package's rule\". Keep the fslink move's reason where the diff already states it, at pattern/PATTERN-lym-files.md:116."
---

### [MEDIUM] The covered-tier half of the card gate's guard tiers has no test

**Location:** `internal/gatecli/scopes_integration_test.go:557`, behavior at `internal/gatecli/scope.go:283`
**Issue:** `computeScope` sets `guardTiers` to the kept listed tiers plus every tier they cover, and the doc, help, template and commit message all state the "or they cover" rule.
The only card-gate rows run under a card key whose tiers cover nothing: the template's `[0]`, and `writeCardKeys(false)`.
The covering config `writeCardKeys(true)` is followed only by a `--gate batch` call.
If `runTiers` were dropped from line 283, a hub whose card key lists a tier that covers tier0 would silently lose every tier0 guard, and no row would fail.

### [MEDIUM] The implementer stencil points a card-gate guard failure at a rule that speaks only of the batch gate

**Location:** `contracts/stencils/webster/webster-body-implementer.md:122`
**Issue:** Lines 76–78 now say that a guard test can fail at the card gate on a file no card lists, and that the implementer fixes it "in this card's own change under the guard-test fix rule of the batch gate section below".
That rule, at lines 122–125, still opens "The batch gate's runs … can fail" and says to fix such a failure "in a ` (fix)` commit of the card that caused it".
At a card gate the card is not yet committed, so the rule the implementer is sent to contradicts the instruction that sends them there.

### [LOW] PATTERN-test-speed gains a general placement rule the entry did not ask for

**Location:** `pattern/PATTERN-test-speed.md:136`
**Issue:** The board entry asks to reconsider why the fslink scan is landing-only, and the diff answers that by moving the scan, a fact `PATTERN-lym-files` now records with its reason.
The extra bullet in `PATTERN-test-speed` turns that answer into a binding rule for every future scan of its kind.
It also repeats the fslink reason in a second rule document.

## Rejected

- code-scope's MEDIUM: the evidence for an existing violation does not hold, because `cmd/lym/uncontainedwrite_test.go` scans `internal/fabricengine`'s source only, not the whole repository, as the affected-set lens also found. The real problem, unrequested scope, is kept at LOW as F3.
- code-scope's LOW on the tier-purity guard: the summary gives the reason the other landing-only `cmd/lym` guards keep their marker, that no one small package owns them. Tier-purity checks a test-tier invariant across every package's test files, so that reason fits it. The board's `## Idea` asks only to reconsider a scan "such as the fslink one", and the diff did that.
- code-tests' LOW on the `--guards` wording of the stderr line: that line is read by people only, so the repository's testing rules give its wording no assertion. The `--guards` behaviour itself is pinned by the invocations at `scopes_integration_test.go:593`.
- code-scope's aside on the long help dropping "no failure" from the exit-75 line: the line still tells the caller to run the same command again. The flag help is no stencil, so the stencil-wording rule does not reach it.
- Plan-time checks of prescribed names, the focus's fourth question: no change builds them. The board entry offers them as an alternative, and the summary turns them down with a reason. This is no finding.
- Quoted figures, the focus's fifth question: the PATTERN edits quote no timing. The summary's 8.1, 28.7 and 4.4 minutes match `docs/research/webster/gate-time-2026-11-28.md:110` and `:181`, and the summary labels them as estimates.
- Empty tier list or a missing guard, the focus's first question: `gateslot/tiers.go:428` refuses a gate key with no tiers. A guard scan that leaves nothing logs and runs no guard step, which `run.go:143` shows.
