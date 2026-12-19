```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked the end state against the decision's stated purpose.

**Decisions walked:**
- **D1**, `bashlookup` left as it is with two table tests, and the root package cut. Purpose met.
- **D2, expiredTurnEnd**, a gated turn end with the files present and the shells past the bound. Facts: gate present, files exist, shells past bound, held turn end. The choice returns Done and the `allOutputFilesExist` call stays in place. Purpose met.
- **D2, gateRecheckDue**, called with its last evaluation and now. Purpose met.
- **D2, handleGatedBoundary**, a failure with budget left, then a re-prompt held busy with no input box. Facts: failed index, terminal, fails, attempts; then the send error kind and the no-box count. Two decision calls do the work, before and after the send effect. Purpose met.
- **D2, evaluateGate**, an entry that returns pending without `pass_on_cap`. Facts: entry flags and the closure's result. The decision names the contract problem and the loop builds the `errors.New` error. Purpose met.
- **D2, usage-limit choice**, `switchAtLoadLimit` on an engine with both capabilities and a limited turn end whose switch answers true. Purpose not met as written: see finding 2.
- **D2, sliceBreach (claudeengine)**, a short file, and a file read before its last modification. Purpose met. Facts filled in the current order keep the read-failure answer of no breach.
- **D2, sandbox probe**, a missing executable (an `*exec.Error`, not an exit error), a signalled probe (exit code -1), and a non-zero exit with output. The plain-value facts reach each branch. Purpose met.
- **D3**, each moved choice above, checked against the audited sets. No counted return or `allOutputFilesExist` site leaves its audited function. Purpose met.
- **D4**, `TestRun_Wait_ForkAuditFailure_KeepsTheClassifiedOutcome`, row "an engine that cannot audit", folded into the rig as D4 states it. Purpose not met: see finding 1.
- **D5**, the claudeengine `tier1` table: a mail-hook row with another strand's flag under `sh` through `execkit`, and a plugin-hook row through `RunPluginHook`. Each process is counted or uncounted the same way before and after. Purpose met.
- **D6**, deleting `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands`. Its four arms and the two waiter arms become rows of the D5 table. Purpose met.
- **D7**, the before call `lym gate test --tier 1 --no-carry` over the four packages, then `lym gate report --slug test-cut-shuttle`. Results:
  - The call carries no filter, so the ratchet is on and `checkCosts` writes each passing package's cost (`ratchet.go:81`, `:219-233`).
  - `runReport` keeps the newest record per package and tier as `latest` (`report.go:328-333`).
  - Purpose met for the figures. On the evidence step, see finding 3.
- **D8**, a `pattern/*.md` background naming a deleted helper. The text is renamed and the entry line is left unchanged. Purpose met.

**Findings:**

1. **MEDIUM, design**, `_lym/discussion/decision-record.md:111-113` (D4).
   - D4 says each capability-set wrapper embeds `fakeEngine`, and that a plain `fakeEngine` holds no opt-in capability but `ForkAuditor`. Both premises fail, so the absent-capability branches cannot be reached under D4 and its Review bullet.
   - The plain fake also holds `SetupScreenGuide` (`fakes_test.go:450`, `engine.go:176-179`) and `InterruptGuard` (`fakes_test.go:460`, `:462`, `engine.go:602-608`).
   - A wrapper that embeds `*fakeEngine` inherits all three, so no such wrapper reaches these refusal branches:
     - "cannot audit the forks" (`wait.go:2067-2069`);
     - the guarded interrupt with no running-turn reading (`interruptguard.go:34-36`);
     - the setup screen with no guide (`startupsetup.go:57`).
   - Today those branches are reached by types that embed the `Engine` interface instead: `auditHidden struct{ Engine }` declared in `wait_test.go:1326`, `backgroundWakeEngine` (`hold_test.go:61`), and `parserlessPasteEngine` and `clearlessPasteEngine` (`session_test.go:604`, `:614`).
   - The D4 Review bullet bans such types outside the rig files, and D4's text admits only wrappers that embed `fakeEngine`.
   - Fix: D4 lets the rig hold capability-hiding wrappers that embed only the `Engine` interface and the chosen capability interfaces. It also corrects the capability list of the plain fake to `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`.

2. **MEDIUM, design**, `_lym/discussion/decision-record.md:75-76` (D2, usage-limit choice).
   - The moving mapping takes capability, limit reading, switch error and relaunch answer as one fact struct. The last two exist only after effects that the first two decide to run.
   - In `switchAtLoadLimit`, `SwitchAccount` runs only when both capabilities are present and the turn end reads limited (`accountrelaunch.go:58-70`).
   - In `switchAccountAtLimit`, `SwitchAccount` runs only past the capability, coverage and limit checks (`:155-158`). Its relaunch answer comes from `relaunchUnderAccount` (`:174`), which runs only after `handledOffset` is moved.
   - A loop that "fills from what it read" therefore cannot fill the struct before the decision without calling the switch unconditionally, which changes behaviour.
   - The function also cannot decide whether the switch is asked, since the loop has already done that.
   - Fix: D2 splits this family into two pure decisions, one before the switch call (ask or not, from capability, coverage and limit reading) and one after it (action from switch error, switch answer and relaunch-declined). Alternatively it moves only the post-switch mapping and names the pre-switch checks as staying in the loop.

3. **LOW, consistency**, `_lym/discussion/decision-record.md:196` (D7, and the D7 Review bullet at `:265-266`).
   - The tier-ran evidence is "each call's test counts in the report's `calls`". A call row sums every non-carried record of the call, guard-step records included, and names no tier or package (`report.go:339-358`, `:398-401`).
   - With the `go` scoper, a narrowed call also runs `//lym:guard` tests outside the scope (`lym gate test --help`). Its count can be non-zero even when the four packages' `tier1` run discovered nothing.
   - Fix: D7 names the call's `tier_runs` entries with `tier: 1` and its scope, or the `latest` entry's `measured` time matching the call, as the evidence that the tier ran over the four packages.

No throwaway repository was created.

Tool calls:
1. Read `wait.go:2060-2075`, `wait_test.go:1318-1335` and `session_test.go:598-620`. Context lacked the fork-audit refusal branch and the bodies of the `Engine`-embedding wrappers, which I needed to run the D4 case.
2. Ran `grep` on the `cmd/lym/filelength_test.go` ratchet entries and `wc -l` on the files D2 changes. Context lacked their lengths, which I needed to check the D2 ratchet step. `wait.go` sits at its ratchet length of 2153, and no finding came of it.
