```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and the result**

- `ParseFixerReport` with `disposition: to-parent`: it is accepted. With `done` it is refused, and the message names the six values. Correct.
- `checkDispositionKeys` with `to-parent`:
  - With an empty reason it is refused with "no reason". Correct.
  - On a scope-class finding with routing on it is refused. On a design finding with routing off it is refused. On a design finding with routing on it passes. Correct.
- `HandedToParent`:
  - A report with nil dispositions gives an empty map.
  - A `to-parent` entry on an id that is not a design-class finding is dropped.
  - A design entry is kept with its reason.
  - Correct.
- `handedFindings` (Bouncer side):
  - A missing fixer-report gives nil, and a lookup on the nil map is safe.
  - A report that does not parse gives nil, silently. That matches its doc; `BuildRoundContext` treats a bad report the same way.
  - Correct.
- `parentFindings`:
  - A review with one design F1 that the fixer handed over and no decision-class finding gives [F1] with its reason. A review that does not read is an error.
  - Timing: the row order is Code-Bouncer → Code-Burler-Review → Code-Burler-Fix, and the Bouncer judges round N after fix N. So round N's fixer-report is on disk when `routeDecisions` and `renderDecisionDetail` run. Correct.
- `routeDecisions` with `EscalateDecisions` off and a handed finding: handled is false, and nothing escalates. The fix row then has `decisions_escalated` false.
  - With `NotifyParent` set, `sendHandedFindings` sends the notice. Correct.
  - With no notifier, `DecisionsRouted` is false, so `CheckFixerReport` refuses `to-parent` and the rule is never offered. Consistent.
- `escalateUndecided` with a handed design F1 at BLOCKING whose ledger entry is open, inside the soft-cap window with `BlockingEscalates` on: wrong (F-A below).
- `settleDecisionAccept` / `decisionRefusal` with a parent accept over a handed BLOCKING design F1: wrong (F-A below).
- `renderDecisionDetail`:
  - The handed line carries the reason, flattened by `oneLine`, and a decision-class line is unchanged. Both reads of the review fail with the same message. Correct.
- `sendHandedFindings` (direct-notifier fix producers):
  - A spawned fix that reached `fixedExit` sends one line.
  - A resumed live fixer goes through `fixedExit` and sends once.
  - A skipped fix writes empty dispositions, so nothing is sent.
  - On gate exhaustion the whole round is archived and nothing is sent; the next round reviews afresh.
  - A restart after a finished round does not re-enter the fix for that round, because `Call` takes the highest complete round + 1. So nothing is sent twice.
  - A missing or bad report logs at Warn and sends nothing.
  - Correct, given that the notice is best-effort.
- `BuildRoundContext`:
  - A routed round N with F1 handed: F1 is held in round N+1's context. Correct for that one round.
  - Carried into round N+2: wrong (F-B below).
- `RecordInScopeContinue` with ids [D1, F1], F1 handed and cause `decision`: accepted. Without the report, F1 is refused. Correct.
  - With cause `budget` (the path F-A shows) the in-scope ruling of F1 is refused with `ErrInScopeCause`. See F-A.
- `greenCallRule` / `fixScopeRules`:
  - `guardsAccepted` false gives a call with no target and no `--guards`. True gives `--guards` with the changed Go packages as targets.
  - Both strings end in a space, so the next sentence joins cleanly. Correct.
- `guardsAccepted` (hubgeom):
  - An absent config gives false, silently. A config that fails to load gives false with a Warn.
  - A loaded config with scoper `none` gives `GoExtras()` false, and with scoper `go` it gives true. This matches the gate's own `--guards` refusal (`gatecli/tiers.go:142-143`). Correct.
- `designHandoffRule`: with routing off it gives "", and the optional marker renders empty. With routing on it gives the rule text. Correct.

**F-A — MEDIUM, design — a handed BLOCKING design finding is held to the BLOCKING checks that skip only decision-class findings**

- **Location:** `internal/shedadapters/bouncerdecision.go:172` (`escalateUndecided`), `:216` and `:274` (`settleDecisionAccept`, `decisionRefusal`).
- **What happens:**
  - Inside the soft-cap window with `BlockingEscalates` on, `blockingEscalationDetail(round, burlerengine.ClassDecision)` counts F1's open BLOCKING design entry. The round then escalates with cause `budget`, not `decision`.
  - That brief lists only ids. The fixer's reason and the decision fragment never reach the parent.
  - `RecordInScopeContinue` then refuses an in-scope ruling with `ErrInScopeCause` (`circling.go`, cause check).
  - Outside the window, a parent `accept` that rules the handed finding out is refused by `refusalLeavingOut(..., ClassDecision)` for a CONVERGED verdict. For CONTINUE or CIRCLING it is held by `openBlockingKeysOf(ledger, ClassDecision)`. That leads to re-judging, then retirement, then a halt at the hard cap.
- **Why it matters:** the brief this diff writes calls such a finding a ruling for the parent, but the parent's accept can never pass it. A BLOCKING handed finding in the soft-cap window loses its reason and its in-scope route.
- **Evidence:** `internal/shedadapters/bouncerdecision.go:172`, `:216`, `:274`; `internal/shedadapters/bouncer.go:1115`, `:1128`, `:1590`.

**F-B — MEDIUM, design — the hold on a handed finding lasts one round unless each later fixer hands it over again**

- **Location:** `internal/shedadapters/roundcontext.go:220-224`, together with `internal/burlerengine/fix.go:144-145`.
- **What happens:**
  - Round N+1's review carries F1 open, as a design finding (the review keeps the class).
  - `fix.go:145` withholds only decision-class findings from the fixer, so round N+1's fixer gets F1 as ordinary work. Nothing tells that fixer the finding is held by the parent.
  - If that fixer defers or fixes F1 instead of handing it over again, three things lapse:
    - round N+1's `parentFindings` no longer holds F1, so the Bouncer does not escalate it;
    - round N+2's context no longer marks it held, since `isHanded` reads only round N+1's report;
    - the held rule's demand for a quoted added entry lapses.
  - A decision-class finding, by contrast, stays held and withheld every round.
- **Why it matters:** this contradicts "the next round's review holds it until a recorded entry answers it", which appears in `designHandoffRule` and the summary. The parent can also be asked about the same finding again every round.
- **Evidence:** `internal/shedadapters/roundcontext.go:224`; `internal/burlerengine/fix.go:145`; `internal/burlerengine/prompt.go` (the `designHandoffRule` text).

Tool calls:
1. Read `internal/shedadapters/burlerfix.go:470-530`. My context lacked the body of `probeLiveFix`, which decides whether a resumed fix reaches `fixedExit` and sends the notice again.
2. Grepped for skip in `internal/burlerengine/fix.go` and `internal/shedadapters/burlerfix.go`. My context lacked how a skipped fix writes its fixer-report, which decides whether `sendHandedFindings` sends on a skipped or restarted round.

I created no throwaway repositories.
