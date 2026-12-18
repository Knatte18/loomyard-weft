# Tenter session_bytes notice names no program, run or hub, and repeats every few seconds

`tenter-bytes-notice-names-no-run` · Task · bug, shuttle, creel · draft

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md), [`tent-local-tcp-blocks-vstest`](design-tent-local-tcp-blocks-vstest.md), [`tent-session-bytes-overrun`](design-tent-session-bytes-overrun.md), [`creel-machine-mail-link-gate`](design-creel-machine-mail-link-gate.md)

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
