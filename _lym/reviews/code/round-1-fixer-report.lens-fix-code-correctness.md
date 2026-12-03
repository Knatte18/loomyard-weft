```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the code this round's fix changed.

no findings

What I traced through the context:
- **`Plan` clamp:** with `next` and the anchor on the last desktop, `start` is `len-1`. A free tile is taken, and a full desktop gives tile -1 with `Overflowed` set.
- **`Runner.Arm`:** when the unload fails, the plugin is recorded again while the script lock is still held. A failed write is logged, and both original errors are still returned.
- **`armHandedWindow` budget:** a script is kept only after a journal read that succeeds before the deadline, and no long step follows on that path. The unloads that ignore the deadline run on paths that keep nothing, or after a non-armed report.
- **`placeLocked`, `seatUntiled`, `lockPlacements` and the watch removal:** the return behaviour and remaining callers hold. The last gate run's only reported failure was `createArchiveTag` in `internal/fabricengine`, which this change does not touch.
- **Changed tests:** the red-check run showed the new and changed planner, flow, seating, end and configreg assertions failing with their code broken.

I made no further tool calls.
