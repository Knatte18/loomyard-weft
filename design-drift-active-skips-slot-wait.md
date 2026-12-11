# A drift capture waiting for a gate slot reads as idle, so its step can be killed

`drift-active-skips-slot-wait` · Task · bug, drift · running · Code-Burler-Review

`driftengine.Active` (`internal/driftengine/spawn.go:446-455`) says it reports whether a capture or a compare is running or queued for a slot.
It probes only the capture lock and the compare marker.
A capture takes its gate slot first and the capture lock after it (`internal/driftengine/capture.go:105`, `:114`), so a capture waiting for a slot holds no lock and reads as inactive.
A compare takes its marker before its slot (`compare.go:73`, `:100`), so only compares are seen while queued.

What goes wrong: the run loop's activity reading (`internal/loomcli/looparm.go:248`) uses `Active` to decide that a step is not idle.
A Drift step whose capture waits behind a busy gate pool shows no activity, and the step idle timeout can kill it.
The package doc (`internal/driftengine/doc.go:43-44`) also says every capture and compare takes its slot before any lock, which the compare contradicts.

Fix in one line: have the capture hold a marker of its own while it waits for its slot, as the compare does, and correct the doc.
