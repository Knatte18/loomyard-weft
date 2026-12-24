---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed rule also allowed the push for any caller whose name carries no slug or does not parse, so a prime session that is itself refused the push could start one that may push. The board entry leaves only the orch and the operator's own shell exempt, so only an empty strand name or the orch role is allowed. The caller's name is read in the verb itself instead of a field filled by the pre-run, so the test covers the reading."
  - id: F3
    disposition: fixed-differently
    reason: "The sentence stands after the repair list instead of under the cleanup bullet, and covers a delete on a remote that any verb's report names."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording says a commit outside a run is left unpushed, but a code-branch push carries every commit origin lacks, whoever made it, so such a commit in a task worktree can reach origin with a later push. The text says it may stay unpushed."
---

# Changes

- F1: `pushCommandPattern` in `internal/shellguard/push.go` also matches a push at the top level after closed heredocs.
  Two push rows were added to `TestRows_PatternsDenyAndAllow`.
  Red check: before the pattern change, `push_git_push_after_a_closed_heredoc` ran and failed with "denies ... = false; want true".
- F2 (fixed differently): `callerMayPush` in `internal/shuttlecli/run.go` decides `Spec.AllowPush`.
  The Long help, the `AllowPush` comment and `pattern/PATTERN-fabric-boundary.md` state the rule.
  `TestRunCmd_FlagsReachSpec` asserts `AllowPush` per calling strand, and is no longer parallel because it sets the strand-name variable.
  Red check: with `AllowPush` forced to true, `TaskSessionCallerMayNotPush` and `PrimeSessionCallerMayNotPush` ran and failed.
- F3 (fixed differently): `contracts/stencils/shed/shed-template-driver-guide.md` leaves a hand delete on a remote to the operator.
- F4 (fixed differently): the refusal text and both edit directives say lym pushes the commits of a run.
  The package docs of `shellguard` and `editdirective` say the same.

# Gate repair

The verify gate failed `TestCLIForm_EveryCommand`: the F2 sentence took the Long help of `lym shuttle run` past its 2000-byte cap.
The push sentence is shorter now, and the sentence on a session that died on an API error moved from the Long help to the file header of `internal/shuttlecli/run.go`.
The test ran and passed after the change.

# Self-check

Every lens fork returned a report.

- fix-code-correctness, LOW, the caller's name was wired in a pre-run no test ran: fixed with my own change, the verb reads it itself.
- fix-code-consistency, LOW, `internal/shellguard/doc.go` still said lym pushes a plain commit without limit: fixed as proposed.
- fix-code-consistency, LOW, the same claim in `internal/editdirective/doc.go`: fixed as proposed.
- fix-proposal, LOW, a refused prime session could start a session that may push: fixed as proposed.
- fix-proposal, LOW, "left unpushed" overstated the case for a task worktree: fixed with my own change.

The consistency fork also left one set unchecked, whether `lym fabric remove --remote` reports the same hand delete.
The F3 sentence now covers any verb's report, so the answer does not change the text.

# Disputed

# Deferred

# Handed to the parent

# Rulings

# Noticed outside the findings, not changed

`CodeDivergedWayForward` (for the prime) and `RewoundWayForward` in `internal/fabriccore/failedpush.go` still name a raw `git push` as a way forward,
which a session with the push row is refused.
The review did not raise it, and a fix needs a choice of which verb those refusals name.
