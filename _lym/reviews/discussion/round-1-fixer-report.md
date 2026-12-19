---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A reader of one call's per-package cost exists, so the fallback to baselines was not taken: package_costs carries a latest entry per package and tier, filled from the newest kept record of the slug (internal/gatecli/report.go:328-333, :500-505), and the slug has no tier runs yet, which is why only baselines showed. D7 reads that entry right after each measuring call, both calls run with --no-carry, the D7 Review bullet asks for the calls' test counts, and the Constraints columns and source line now name the tier 2 baselines."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The premise holds (pluginhook.go:196 starts sh through exec.CommandContext). The self-check showed that moving the plugin-hook kind onto execkit would drop the only test of RunPluginHook's timeout and exit-error rules, so D5 keeps the plugin-hook rows driving RunPluginHook and the criterion states they go uncounted before and after, instead of naming and excluding added processes."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md`, with a Round 1 entry added to `_lym/discussion/support-log.md`.

- F1 (fixed differently): D7 now reads its cost figures from the `latest` entry of each package's `tier: 1` row in `package_costs`.
  The before call and the after call both run with `--no-carry`, and each call's `calls` test counts are evidence that the tier ran.
  The Constraints table now labels its columns as `tier2` baselines, and its source line says the same.
  The plan-writer note asks for `--no-carry`.
- F2: D4 keeps capabilities opt-in by wrapper type, and options set only scripted data.
  The D4 Review bullet now bans fake types only outside the rig files.
- F3: D2 settles each family by function, as moving, folding only or staying.
  The attach disposition now sits under folds only.
  The two wait classifiers are named as audited methods that already exist.
  The D2 criterion now applies to every decision named as moving.
  The function names come from my own reading of the code and two read-only lookup subagents, and the self-check checked them against HEAD.
- F4: D5's corpus bullet and D6's first Deleted bullet now define cover.
  D6 keeps critical cases.
  Both `tier1` tables now take one row per kind and per shell-side branch, with the creel mail hook as the example.
  The D6 Review bullet now names the kept assertion that fails on each deleted test's break.
- F5: D3's bound now names the six scanned files and says the scan reads none of D2's new files.
  A new D3 Review bullet keeps the listed markers and `Errorf` out of those new files.
- F6: D6 names the two `testdata` directories, judged by the bullet's own test.
  A recording whose only reader is deleted goes to the row that takes that test's rule.
  The reviewer's per-file reader list was left out, because it does not match the files on disk (for example, `audit_test.go`, not `audit_*_test.go`).
- F7: D2 and its Review bullet now say an entry is lowered, or removed once the file is within the cap.
- F8 (fixed differently): see the dispositions above.
  The support log records that this reverses the Turn 4 rejection.
- F9: the sandbox exec test keeps its missing-executable and signalled rows.
  Only the mapping of an exit status the exec already returned goes to `tier0`.
- F10: the second Open risks item is now a question to the parent.
- F11: "at Plan-Burler-Review" is now "in Plan".
  The board shows the entry back at Plan-Burler-Review, so a stage name would go stale.
- F12: both `bashlookup` tests are now described as tables.
- F13: the env-file kind now runs under `bash`.

No test was added or changed, so no red check applies.

## Self-check

- fix-consistency, LOW: the past-finding Deleted bullet and the D6 Review bullet ignored the critical-case keep. Fixed: both now exempt a critical case.
- fix-consistency, LOW: the `PATTERN-file-length` bullet in Constraints did not mention removing a ratchet entry. Fixed.
- fix-consistency, LOW: D2's lead and criterion still covered only run-loop decisions, while the engine moves are reached through a file read or an exec. Fixed: the lead admits those, and the criterion says "deleted tests".
- fix-claims, MEDIUM: the attach functions do not take every fact as a value, since each makes an output-file check. Fixed: the bullet now excepts that check.
- fix-claims, LOW: the scan does not audit every return of the attach functions. Fixed: it now says it audits their negative-verdict returns and output-file check.
- fix-proposal, MEDIUM: the plain `fakeEngine` already holds `ForkAuditor` (`fakes_test.go:504`, `wait.go:2067`). Fixed: D4 names it as the one capability the plain fake keeps.
- fix-proposal, MEDIUM: a `tier0` row cannot build an `*exec.ExitError`. Fixed: the sandbox fact struct now holds plain values.
- fix-proposal, MEDIUM: an `execkit` row would drop `RunPluginHook`'s tests. Fixed: the plugin-hook rows drive `RunPluginHook`, and the F8 criterion was reworded to match.
- fix-proposal, MEDIUM: the critical-case Kept bullet forced a duplicate row. Fixed: a covering kept row or flow is now enough.
- fix-proposal, LOW: a recording whose only reader goes without a moved rule was left unread. Fixed: it goes with that reader.
- fix-way-forward, LOW: the exclusion of uncounted processes had no rule. Fixed: the plugin-hook rework above replaced the exclusion, so no subtraction is needed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
