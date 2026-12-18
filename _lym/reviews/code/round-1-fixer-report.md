---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed last sentence moved a comparison to --host local only when every --host farm call ran host local, so a side the farm can never run, such as a checkout that stays local, would be repeated without end. The spec moves the whole comparison when the farm cannot run one side, and bounds the repeats."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The appended clause says a timed call is not repeated with --host local alone, not that it is never repeated so, since the rule moves the whole comparison when the farm cannot run one side."
---

# Round 1 fixer report

## Changes

- **F1:** the rule is the deployed spec `contracts/specs/gate-timed-host-spec.md`, printed by `lym gate timed-host-rule` (`internal/gatecli/timedhost.go`).
  The fragment and its registry, embed and marker rows are gone.
  The orch role, the answerer and both darn Step 4 lists name the verb.
  `AnswererPrompt` reads with `stencilstore.Read` again.
  The read-only shell guard now allows `lym gate timed-host-rule`, without which the answerer could not run it.
  The darn pair's repeated-line count needed no change.
- **F2:** `jobPhraseRows` has a row for the rule, owned by `gate-timed-host-spec`.
- **F3, F4:** the spec compares only runs naming the same host and `farm-throttled` mark, and says what to do after a fallback or a failed farm call.
- **F5:** the four way-forward messages and the `farmdoc.go` prose carry the clause.
- `docs/overview.md` lists the verb.

Commits: `7e3871558`, and `6f0a9fc6c` for the self-check.

### Red checks

Each of these failed with its covered code broken, and passed after the restore:

- `TestRegistry_NamesAndDefaults`: with the registry entry removed, the names list lacked `gate-timed-host-spec`.
- `TestJobTexts_JobPhraseOnlyInItsOwner`: with a rule phrase added to `darn-fragment-make-change.md`, it named that stencil.
- `TestRows_PatternsDenyAndAllow/read-only-lym_gate_timed_host_rule` (tier 1): with the `gate` allow entry removed, the call was denied.
- `TestFailedRunLabel/NuGetRestoreError`: with the clause removed from `closing.go`, the message lacked it.

The expected string of the last test gained the word "alone" after its red check, in the self-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `gatecli` line of `docs/overview.md` omitted the verb: fixed.
- fix-proposal, MEDIUM, a side the farm cannot run had no terminating step: fixed.
- fix-proposal, MEDIUM, the way-forward clause left a refused or tool-skipped timed call with no step: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
