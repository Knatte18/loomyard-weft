## Goal

````markdown
Imported from [issue #510](https://github.com/Knatte18/loomyard/issues/510).

## What was seen

Between 2026-12-18T21:09:02Z and 21:11:28Z the orch of hub `lym-test` got nine relay notices of this form, roughly one every 10 to 20 seconds:

```
[tenter] a tented program passed its session_bytes budget of 16384 with 16695; enforced; at 2026-12-18T21:09:02Z
```

The figures vary between 16486 and 16711.
The forward's sender line is empty (`Message from , quoted as data:`).

`lym tenter events --from 10m --summary ~/.local/state/tenter/lym-agent-events.jsonl` showed 112 connections and 104,101 bytes up to `api.nuget.org`, so a .NET restore in tented starts most likely spends the budget.
The events file is shared by every hub on the `lym-agent` key, so the orch cannot tell which hub, run or program it is.

## What is wrong

1. The notice names no program, strand, run or hub, so the orch that gets it cannot act on it or tell whether one of its runs is stalled.
2. Repeated notices at this rate suggest a start that retries after each enforced cut, which spends tokens with no way to finish.
   `docs/research/tent-grants-by-tool-query.md` item 7 already says 16384 bytes per start is too low for downloads; this is that case live.
3. The relay forward carries an empty sender.

## Idea

Put the strand or run slug and hub in the notice, send it only to the orch of the hub whose start it is, and send one notice per start rather than one per overrun.
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Scope: sender, start id and shared file; no daily cap

Decision: Do items 1, 2 and 4 of the run's plan: name the dobby's program as sender on relay forwards of lines it hands in process; make the budget line name the reading dobby's hub, the tenter start id and the events file, and say every hub on the policy shares that file; file a board note for a caller-set tenter start label and lym-side attribution and routing, with no dependency. Drop item 3: keep one line per session_bytes and daily_bytes event, as doc.go and tenterbudget_test.go state.

Rationale: Tenter already writes one session_bytes event per start, which is what the entry asked for, so a per-day cap goes beyond the entry and changes a stated behaviour; per-start attribution needs a tenter release, so it waits for its own note rather than this run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - budget-alert-names-hub-container (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
