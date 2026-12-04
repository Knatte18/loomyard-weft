```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I tried to break each proposal and could not.

- **F1 (clock field on `listenerLeaser`):**
  - The liveness probe reads only `proc.IsRunning(record.PID)` and `farmlisten.Held(paths)` (`internal/gatecli/farm.go:394`), so a shifted clock does not stop it finding the listener live.
  - No construction site is left without `now`. The grep over `internal` found three keyed literals, and all now set `now: time.Now`. A site that missed it would panic on a nil call.
  - The row arithmetic holds because `readAt` is taken after `StartOnFreePort` returns:
    - Rows 1 and 2 read a few milliseconds after the start, under the 45s grace.
    - Rows 3 and 4 read at or after the grace, and `AwaitsFirstDial` uses `<`, so the boundary reads as not awaiting.
    - Row 3's stamp is 1s before `readAt`, inside `farmStartRetry`.
    - Row 4's stamp is 15s before `readAt`, a different row from the one that fails on `farmStartRetry`, and its error text is the "no farm is connected" one.
  - Future-dated stamp mtimes in rows 3 and 4 are harmless. `awaitedDial` computes `now.Sub(started)` from the same `readAt`.
- **F2 (`FirstDialGrace` doc):** The doc now says what the review's evidence says (one candidate's 15s dial timeout, with a later dial after an unreachable candidate). No sibling comment or doc names the old "handshake" wording that I could see.
- **F3 (`**Door:** one-way`):** It is the value the rubric requires, and `lym loom validate-description` returned `ok: true`.

Calls made:
1. `grep` for `liveListener` in `internal/gatecli`, plus a `time.Now` check in `farmchoice.go`: the context held neither the probe's body nor the final construction line.

No throwaway repositories created.
