```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency — checking that the round-3 change set agrees with the sibling cards, rows and cross-references it touches.

**LOW** — Card 9, the `FarmLease.Run` sentence (line 65 area) against card 11, lines 46 and 70.
The new text has a mid-upload drain refusal close the socket, "which ends a write `tree` is blocked in."
The same sentence still says "an error from `tree` before the run started returns that error", so once the socket closes, `Run` has two outcomes: the `tree` write error or the `*FarmRefusal`.
Card 11 reads both as `fallback`, so the behaviour holds.
But the cause line card 11/12 prints can name a write error where the drain was the cause.
The sentence never says the refusal wins over the `tree` error it caused.

**LOW** — Card 9's `drainWhen` signature in Create against the new `DrainFiles` paragraph.
The signature is `func (h *hub) drainWhen(ctx context.Context, draining func() (bool, string), stop context.CancelFunc)`.
It takes `Draining` as a parameter, but the new text has it watch `Options.DrainFiles`, which no parameter carries.
Either the files come from the hub's options while `Draining` is passed in, or the signature is stale.
Evidence: the Create list in card 9 and the paragraph "`drainWhen` watches each such file's directory through `fswatch.Watch`".

**LOW** — Card 9's Uses against the new `DrainFiles` sentence.
The sentence names `configDirs` ("`gateslot.ConfigFiles` over `configDirs`"), but Uses adds only `internal/gateslot#ConfigFiles` and `internal/gatecli#farmTokenPath`, not `internal/gatecli#configDirs`, which `internal/gatecli/run.go:487` defines.

**LOW** — Card 9's cut-upload paragraph against card 8, line 40.
Card 8 says that when `tree` fails, `runRelay.start` itself "sends `FrameRunCancel` in place of the end, unregisters the run".
Card 9 now also calls `runRelay.cancel` from its own goroutine for the same run, so the farm gets two `FrameRunCancel` frames for one run id.
Neither card says the second is harmless, or that `cancel` is a no-op on a relay `start` already ended.

No other sibling disagrees:
- Card 11 (lines 46, 70) and card 12 (line 48) already treat a drain refusal before the run started as `fallback`.
- Card 12, line 41 defers to card 9's drain bound.
- Card 12's twin wait text and its `PATTERN-daemon-wakeups` bullet both changed to the one-to-eight-second backoff.
- In card 7, line 67's seam statement matches row 91, and row 92 still relies on the default real overdue timer, as the file-wide values at line 86 allow.

Tool calls:
- One grep over `_lym/plan` for "once a second", drain, "real timer" and overdue, to find sibling mentions in cards the fixer did not open (00, 01–06, 08, 10, 11, 13 beyond those shown).
