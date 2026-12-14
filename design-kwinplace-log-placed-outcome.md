# Log where a placed window ended

`kwinplace-log-placed-outcome` · Task · enhancement, termwindow · running · Code-Burler-Review

## Seen

A placement that succeeds logs only `kwinplace: planned the window's place` with its plan, and nothing once it has moved the window.
On osl46 a report that placement does not work could not be told apart from a success in the logs: the plan said B2 tile 1, and no later line says where the window stood.

## Idea

Log one Info line when a placement ends, naming the desktop, output and tile the window stands in after the move, as KWin reports it, beside the planned ones.
