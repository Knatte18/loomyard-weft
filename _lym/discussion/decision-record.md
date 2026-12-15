## Goal

```markdown
## Seen

The operator's review of the hub view (2026-12-15) found four panels that mislead.

### Gate list too long

The gate panel keeps every ended run from the last 24 hours (`gateRunsWindow`, `internal/hubview/gateruns.go`), with no count cap,
and collects runs from every live hub (the loop over `request.Hubs`), not only the page's hub.

### Farm unpaired on a paired machine

The view says "No farm machine is paired with this hub" though Septim is paired.
The panel (`internal/hubview/templates/farm.html`, `internal/hubview/farm.go`) gets its machines from `gatecli.FarmMachinesOfHub`,
which keeps a machine record only when its `Keys` name this exact hub path.
The one machine record lists only the loomyard and lym-typescript hubs, so every other hub's page says unpaired.
A machine record that fails to read is also skipped in silence and shows as unpaired.

### Idle orch counted as an ask

Many hubs show "inbox 1", such as "scr:orch · asks 18h41m44s ago", with nothing for the operator there,
and clicking the item leads nowhere.
The item is no mail: it is a `KindAsking` item for a prime session in `SessionAsking` (`internal/viewcli/runs.go`, `internal/hubview/inbox.go`).
`judgeTurnEnd` (`internal/shuttleengine/sessionstate.go`) puts any interactive session whose turn ended without output files in `SessionAsking`
with cause `SessionCauseAwaitingInput`, so an orch idle at its prompt asks for as long as it sits there, and `OperatorCount` counts it.
A prime session has no slug, so the item has no `RunURL`, and the inbox template gives only halts, answers and pull requests a form.

### Farm down while it is up

`internal/hubview/farm.go` reads up as no error and an empty `State.DownReason` (`internal/farmlisten/state.go`),
which is non-empty whenever the hub has no live listener or the listener holds no connection.
The listener starts only on demand, at the hub's next `lym gate test`, so a hub that ran no gate lately shows down.

## Change

- Gate panel: show only the page's hub; ended runs only within a short window and under a small cap, failed or blocked ones first.
- Farm panel: list every farm machine of the user.
  A machine that holds no record of this hub is its own state, naming the pair command for this hub.
  A record that fails to read shows as an error, never as unpaired.
- Inbox: count and list only a session that asks a question (`SessionCauseAsk`), never one idle at its prompt.
  Give an asking item a way to the session, such as opening its pane.
- Farm state: tell apart a listener that is not running (idle, starts at the next gate) from one that runs and cannot reach the farm;
  say "farm down" only for the second.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gaterows-test-ended-row-fields (class consistency, severity MEDIUM, open in rounds 1)
  - reed-bar-farm-idle-state (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
