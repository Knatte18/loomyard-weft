```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix change set (commits for F1-F6) for agreement with its surroundings.

Sets left unchecked: none. F6's caller set is complete: `roundsnapshot.go` and `roundcontext.go` are the only readers of `RecordedRulings`, and nothing still names `RecordedRuling`. The F4 notice-description sites in `contracts` and `docs/overview.md` need no change. F1, F2, F3 and F5 cover their sites.

1. **MEDIUM.** `contracts/stencils/burler/burler-step-fix.md`, parent ruling rule, with the new "narrows what another finding of it asks for" sentences. No disposition is stated for a narrowed finding that is not `decision`-class, and the obvious choice is refused.
   - `internal/burlerengine/fixerreport.go:186` rejects `ruling` unless the finding's class is `decision` and decisions are routed. The rubric's disposition list says the same ("`ruling` is only for a parent ruling on a `decision`-class finding").
   - The unchanged text of the same section says "Record every ruling in the fixer-report's `Rulings` section, never under `Disputed` or deferred". A fixer can therefore reasonably pick `ruling` and fail the report check.
   - A finding that the ruling rejects entirely has no stated disposition at all.
   - A fix is one sentence: a narrowed finding takes `fixed` or `fixed-differently` (with the ruling as `reason`), never `ruling`.

2. **LOW.** `internal/loomcli/ruling.go`, the new `notifyLiveRuns` call with `halted`. The held-back reasons it can put on the envelope are false for a ruling.
   - `heldBackReason` (`internal/loomcli/decision.go:569-572`) says "the fresh session the run's re-entry starts carries the decision" and "the run's re-entry sends the strand the entries it lacks".
   - A ruling is not an added entry, and the Weaver re-entry sends only entries.
   - This applies only to a halted run with a leftover Webster or Weaver strand.

3. **LOW.** `internal/loomcli/ruling.go`, the `decisionRuleCmd` `Long` text. The added sentence leaves one help line far longer than its neighbours: "and refuses a --call too long for that notice. A ruling sets no scope: work it leaves outside the run is a board". The paragraph needs rewrapping.

Tool calls:
- grep for `RecordedRuling`/`RecordedRulings` and `rule` invokers, to get F6's full caller set, which my context did not show.
- grep of `decisioncmd.go` wiring and `fixerreport.go` disposition checks, since neither file had been read.
- grep for notice descriptions across docs and contracts; the output was too large to show and was mostly research notes.
- the same grep narrowed to `contracts`, `docs/overview.md` and `docs/reference`.
