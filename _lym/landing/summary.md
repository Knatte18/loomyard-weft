# Burler fixer: green call by scoper, unbuildable design finding to parent

Two fixes to the burler fix half.

## The green call under a scoper that refuses `--guards`

A source-scope fixer was told that green means a passing gate call with `--guards`,
plus a line saying to drop the flag "under a scoper that refuses `--guards`".
Nothing told the fixer which scoper the hub runs, so a fixer on a hub with scoper `none` ran the refused call and reported the refusal.

- `burlerengine.Geometry` gains `GuardsAccepted`.
  `hubgeom.BurlerGeometry` sets it from the hub's gate config: true only when the language row takes Go's extras, the same test the gate's `--guards` refusal makes.
  A hub with no gate config, or one that fails to load, reports false, since a call without the flag runs under every scoper.
- `fixScopeRules` renders the green-call sentences through `greenCallRule`.
  With `GuardsAccepted`, the call carries `--guards` and names the changed Go packages as targets.
  Without it, the call names no target and no flag, and the text says the hub's scoper refuses `--guards`.
- `composeFixPrompt` takes a `fixConditions` value, which holds the hub and round facts the fix step renders by.

## A design finding no fix round can build

A fixer whose `design` finding asked for something the codebase has no place for, or for a redesign, had only `disputed` or `deferred`.
Only `decision`-class findings reached the run's parent, and a finding deferred once could close with no ruling.

- New fixer-report disposition `to-parent` (`DispositionToParent`), with a required `reason`.
  `CheckFixerReport` admits it only for a `design`-class finding on a round that routes findings to the parent (`DecisionsRouted`).
  `HandedToParent` returns the handed findings' reasons from a report.
- The fix step gets an optional `design_handoff` marker.
  On a routed round it renders the rule: when to hand a design finding over, what its reason must name, and that a finding whose premise is false is still disputed.
  The fixer-report rules list `to-parent` beside the other dispositions.
- The handed finding reuses the existing routing of `decision`-class findings:
  - The Bouncer's decision escalation (`routeDecisions` through `parentFindings`) takes the handed findings beside the decision-class ones.
    The escalation brief's line for each handed finding carries the fixer's reason.
  - A fix producer that notifies the parent directly, rather than through the Bouncer, sends the handed findings with their reasons once the fix finishes (`sendHandedFindings`).
  - `BuildRoundContext` marks a handed finding held on the next round's prior findings, so the review keeps it until a recorded entry answers it.
  - `RecordInScopeContinue` accepts a handed finding's id, so the parent can rule it in scope as it can a decision-class finding.
    `ErrInScopeFinding` and its message now speak of the findings the parent rules on.

### Design decisions

- The hand-over is a fixer disposition, not a new finding class, so the reviewer's classes and the round checks stay as they are.
  The Bouncer and the round context read the fixer-report to tell which design findings moved to the parent.
- An accept recorded over a BLOCKING handed finding meets the same refusal check as an accept over any other open BLOCKING finding of a non-decision class.
  The refusal check leaves out decision-class findings by class.
  A handed finding stays `design`, so a parent that rules the finding out records an entry and continues, and the next round's review resolves it by quoting that entry.
- A fixer that finished before a restart, whose round is then handed on unjudged, sends no notice on the restart.
  The direct notice is best-effort, as the decision-class notice is.

## Tests

- `TestComposeFixPrompt_Conditions` covers the green call under each scoper and the hand-over rule on routed and unrouted rounds.
- `TestCheckFixerReport` gains rows for a passing hand-over and for a hand-over with no reason, on a non-design finding, and on an unrouted round.
- `TestBouncer_DecisionEscalation` covers a handed design finding escalating with the fixer's reason in the brief.
- `TestBuildRoundContext`, `TestRecordInScopeContinue` and `TestBurlerFixProducer_Call_SendsDecisionFindingsToTheParent` cover the held mark, the in-scope ruling and the direct notice.

## Merge danger

**Door:** two-way
**Blast radius:** burler
