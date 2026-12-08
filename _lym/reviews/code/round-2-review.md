---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "The arbiter's ruling arbiter-r1-656315 rules it in scope, flag only. No commit of the range adds the Reinterpretation: internal/shuttleengines/shuttleengines.go is untouched and its ConfigModule still has no Reinterpretations field. Carried as F6, class design."
  - id: F2
    status: resolved
    answer: "summary.md's Merge danger door reads one-way, and Design decisions names the changed balance of a tuned claude.pacing.weights value. Naming the flag the ruling asks for rides with F6."
  - id: F3
    status: resolved
    answer: "windowRoomScore takes min(pacing.horizon, statusLineWindowLengths[fiveHourWindow]) as its reference, so an unused or lacking window with no session rate scores 1 at a horizon above five hours as well as below."
  - id: F4
    status: resolved
    answer: "TestOrderCandidates gains AnAccountWhoseFiveHourResetPassedWithLessWeeklyUseRanksFirst at 97% with a passed reset. Counted as current, that reading forecasts over the 95% target and puts account 2 first, so the row fails then."
  - id: F5
    status: resolved
    answer: "docs/overview.md now reads 'Each scores about 1 at its even reference'."
findings:
  - id: F6
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/claudeengine/pickorder.go:84
    summary: "The rescaled pick factors change what a set claude.pacing.weights value does to the pick. The arbiter ruled a flag-only Reinterpretation on the claude module in scope (ruling arbiter-r1-656315), and the tree still lacks it. The fix sites are internal/shuttleengines/shuttleengines.go and internal/configreg/configreg.go, plus a new claudeengine reinterpret file. _lym/landing/summary.md's Design decisions section does not name the flag either."
    fix: "Add exported field `Reinterpretations []configreg.Reinterpretation` to ConfigModule in internal/shuttleengines/shuttleengines.go. Do not import configreg there, since configreg imports shuttleengines. Declare the field as a local type of the same shape, or pass ID and Rewrite as two fields, and have internal/configreg/configreg.go's loop over shuttleengines.ConfigModules() (line ~196) copy it into Module.Reinterpretations. In claudeengine, add an exported constant, for example `PacingWeightsRescaledReinterpretationID = \"claude-pacing-weights-rescaled\"`, and an exported func `FlagRescaledPacingWeights(existing []byte, _ []configengine.HubWorktree) (rewritten []byte, rewrote, flagged []string, err error)` modelled on orchengine.FlagRemoteControlDefault in internal/orchengine/reinterpret.go. It parses existing and returns existing unchanged with no flag when the file sets no pacing.weights. When the file sets it, it returns existing unchanged with one flagged line. That line says each pick factor now scores about 1 at its own even reference instead of in points an hour, and asks the operator to re-tune the weights or unset them with `lym config claude --unset pacing.weights`, naming the key through configengine's key-name helper. Register it on the claude row with no RunsWithoutFile and no rewrite. Add one tier-0 table test with rows for a file that sets pacing.weights (one flagged line, bytes unchanged) and one that does not (no flag). Add no machine-file load warning. Under ## Design decisions in _lym/landing/summary.md, add a sentence naming the flag, and keep the one-way door. Unverified: whether configreg's own registration tests (internal/configreg/configreg_test.go) pin the claude row's empty Reinterpretations list; read them before the edit."
---

### [MEDIUM] The ruled pacing-weights reinterpretation is still missing

**Location:** internal/shuttleengine/claudeengine/pickorder.go:84
**Issue:** The arbiter's ruling arbiter-r1-656315 settles round 1's F1 in scope, flag only.
It asks for a Reinterpretation on the claude module's config row that flags a hub base `claude.yaml` setting `pacing.weights`, with a way forward.
It also asks for a unit test of the flag set and unset, and for the flag to be named under the landing description's Design decisions.
None of the range's commits after the ruling adds it.
Those are the F3, F4 and F5 fixes and a docs fix.
`internal/shuttleengines/shuttleengines.go` is outside the diff, and its `ConfigModule` has no Reinterpretations field.
`configreg.Modules` copies only Name, Template, OpenMaps, CheckLoad and Spec from each engine module, so the claude module carries no reinterpretation.
On focus item 1, the tree does not meet PATTERN-config-layers' Config reinterpretation rule for the rescaled weights.
The ruling, not the machine-layer argument of round 1's choice (a), is the recorded reason, and it asks for the flag.

## Focus notes

- Focus 1: settled as F6 above.
  The ruling rules out a machine-file load warning, so none is owed.
- Focus 2: `_lym/landing/summary.md` calls the door one-way.
  Its Design decisions section says a tuned `claude.pacing.weights` value gives a different balance, which agrees with how the diff treats such a value.
  It does not yet name the flag the ruling asks for, which F6 carries.
- Focus 3: in `windowRoomScore`, a lacking five-hour window has resetsIn 5h, used 0 and no five-hour samples, so its session rate is 0.
  At `claude.pacing.horizon` ≤ 5h, its horizon and reference both equal the pacing horizon.
  Above 5h, both are 5h.
  Either way it scores exactly 1.
  An unused window with a passed reset takes the same path and scores 1 when no session rate is measured.
  With a measured session rate it scores (target − rate × horizon) / target, a little under 1.
  This matches doc.go, template.yaml and docs/reference/claude-accounts.md for the no-rate case they describe.
  The unconditional "scores 1" wording leaves out the session's own share.
  This round admits only BLOCKING new findings, and that gap is not BLOCKING, so it is not raised.
