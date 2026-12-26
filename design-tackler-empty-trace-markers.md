# The batten tackler does not start when no trace directory resolves

`tackler-empty-trace-markers` · Task · bug, batten, shed · draft

Depends on: [`groundwork-dossier`](design-groundwork-dossier.md)

## What was seen

The batten run of `auto-button-inherit` halted at Land on 2026-12-25, and its tackler never started.
The drive report says:

`the tackler could not judge the stop: sheddriver: tackler prompt: fill stencil "shed-template-tackler": stencil: unfilled top-level marker(s): driver_log, trace_dir`

The stop then went to the orch, although a resume a few seconds later was all it needed.

## Likely cause, read from the code and not reproduced

`internal/battencli/drive.go` fills the two markers from `logger.TraceDir()` and `logger.TraceFile()`.
Both return an empty string when no trace directory resolves in the process, and the stencil refuses an empty marker.
Why none resolved in this driver is not looked into.

## Expected

- The batten driver finds its trace directory, or the prompt says `none` for each missing path, as `pathOrNone` already does for `report_path`.
- A missing log path never keeps the tackler from judging a stop.
