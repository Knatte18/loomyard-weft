---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Outcome (a) taken for both paths, with two departures from the proposal. No `lym loom land` verb exists (no cobra `Use: \"land\"` in internal/loomcli); the record now names Finalize's landing (internal/loomcli/landingdeps.go) run inside `lym loom step`. `lym board intake import` also comments and closes (internal/boardcli/intake.go intakeImport, CommentAndClose), so its skip is decided too. The stencil change reuses the existing `failed` report line instead of a new outcome word, since the dobby already keeps failed issues out of its listing (internal/dobbyengine/intake.go IntakeState.Failed)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "RunState holds no account field; the account a run launched under lives in claudeengine's launched-account record in the run directory (readLaunchedAccount, internal/shuttleengine/claudeengine/accountenv.go), so D2 names that record. RevivalWrap serves every reed revival (reedcli/cli.go:137, battencli/wire.go:1376, areacli/inside.go:273), so a strand no shuttle run started takes the account a launch would get now instead of refusing; an unreadable run record or a run naming no account still refuses."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Capping every budget kind at one line a day silences a second start's session_bytes alert, the event the alert exists for, and falsified D1's doc statement. The cap now applies only to host_bytes and new_hosts, the kinds that carry a host; session_bytes and daily_bytes events, which name no host, keep one line each."
---

# Round 2 fixer-report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md` and `_lym/discussion/support-log.md`.

- F1 (fixed differently):
  - D1 drops `No tented lym path needs a GitHub write`.
    It names the intake agent (started through shuttle's runner, so tented) and its stencil's close steps.
    It names the import's comment-and-close, and Finalize's landing inside `lym loom step` under either driver, with a detached Go driver keeping its starter's tent.
  - Tenting disables both:
    - A marked `lym board intake close` refuses before any GitHub call or board write.
    - A marked import writes the board and skips its close.
    - The stencil gives an issue whose close refuses its `failed` line at once, with no retry.
    - A marked Finalize landing refuses and halts the run, with `lym loom step` from a host shell as the way forward.
  - D1's Bound says so.
  - Scope In has a new line for this, plus a tier0 acceptance row and a Review row for the stencil.
  - The `docs/overview.md` Review row names the board intake and landing rows.
  - The Open risks line on `lym loom land` and `lym board intake` is dropped.
    A new line takes its place: that a Finalize halt releases the run lock is unread.
  - The support log's walkthrough 4 line is corrected, and question ledger entry Q15 is added.
- F2 (fixed, outcome a):
  - D4's checks also refuse a tent that can list or open the new directory or anything under it, whether or not a token file exists there yet.
  - D4's Bound declares the old-place window as a departure, citing `no lym credential readable in a tent`.
  - The `PATTERN-tent-exits` entry names the exception, within the 280-character rule-text cap at 276.
  - The PATTERN Review row names D4's window.
  - The D4 tier1 row gains the empty-new-directory case.
  - Ledger entry Q16 is added.
- F3 (fixed differently): D2's revival bullet now works from the revived strand's GUID.
  - It finds the run with `findRunByStrand` and passes the account in claudeengine's launched-account record.
  - A strand with no shuttle run takes the account a launch would get now.
  - An unreadable record, or a run naming no account, refuses.
  - The Open risks line on `RevivalWrap` callers is dropped, and the D2 acceptance row is updated.
  - Checked: `RunState.StrandGUID` is set from the reed `strand.GUID` (`internal/shuttleengine/run.go:773`).
- F4 (fixed): D8's receiver bullet now reads the run record found by the strand's GUID.
  The revival writes `Tented` false without tenter (switch off, or the warn path in `revivalLine`) and true when it wraps the line.
  A new D8 row covers a receiver revived without tenter after a tented launch.
- F5 (fixed differently): D6 caps `host_bytes` and `new_hosts` at one line per kind a UTC day.
  - Later events of those kinds are counted in the dobby's log and summed in the next day's first line.
  - `session_bytes` and `daily_bytes` keep one line per event.
  - The Bound is restated.
  - D1's doc statement about alerts is restated to match.
  - The Constraint now says `new_hosts` events carry `host` (tenter's `admitTunnel`, budget.go).
  - The D6 tier0 row is updated, and ledger entry Q17 is added.
- The Auto-mode assumptions line now lists D6 among the decisions resting on ledger picks.
- The support log gains a Round 2 section.

No test was added or changed: the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW, ledger lacks the round's picks: fixed (Q15 to Q17, and the Auto-mode line names D6).
- fix-consistency, LOW, overview Review row omits the D1 refusals: fixed.
- fix-consistency, LOW, PATTERN entry omits the landing and intake refusals: fixed (`no GitHub write from a tent`).
- fix-consistency, LOW, no criterion for the stencil change: fixed (Review row).
- fix-claims and fix-way-forward, MEDIUM, merged: a host-shell `lym loom step` can be refused as busy while the driver holds the run. Fixed: the refusal halts the run at Finalize so its driver lets go, and the unverified lock release is under Open risks.
- fix-proposal, MEDIUM, a per-kind cap silences a second session's alert: fixed differently (F5 above).
- fix-proposal, MEDIUM, a refused intake close is handed back on every run: disputed, premise false. `IntakeState.Failed` leaves failed issues out of the dobby's listing until a listing no longer shows them open (`internal/dobbyengine/intake.go:56-57`), and the stencil writes the `failed` line.
- fix-proposal, LOW, the revival refusal hits strands no shuttle run started: fixed (F3 above).

## Disputed

None of the review's findings.
The one self-check dispute is listed above.

## Deferred

None.

## Rulings

None.
