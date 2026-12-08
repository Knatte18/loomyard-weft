# Narrow the area's creel directory rule to sockets

`lym-calls-tenter-followup-083fbf` · Note · enhancement, config

The area's rule on the hub's creel directory grants tenter's write access name, so a confined session may make any file, directory, symbolic link or fifo in a directory under the host's lym temp root that hubs outside the area dial into. The intent is only that the creel daemon makes its socket there and removes a stale one. tenter v0.1.0 exports no access name for make-socket plus remove-file, and lym names no Landlock right. Once a tenter version exports such a name, the change that moves lym to that tenter version narrows the rule and turns the area test's file write in that directory back into an expected denial.

The arbiter of run lym-calls-tenter left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Keep the write rule on the hub's creel directory at internal/areaengine/ruleset.go:70 (option a), since tenter v0.1.0 has no narrower access name and the record makes a tenter upgrade its own task; the fixer replaces "a little wider" in _lym/landing/summary.md under Design decisions with the plain statement that the area may make any regular file, directory, symbolic link or fifo in its creel directory, where the removed ruleset allowed only make-socket and remove-file, and keeps F1's assertion that a file write there succeeds.
