# Stop the reed watchdog rereading whole transcripts

`watchdog-reads-transcripts` · Task · enhancement, reed · running · Code-Burler-Review

The reed watchdog's name repair reads each live strand's whole transcript every 10 to 60 s (`internal/shuttleengine/claudeengine/sessionname.go`).
With a 194 MB orch transcript it read 1.2 to 1.8 GB per ten minutes, at up to 141 % of a CPU in bursts.

Fix idea: keep the offset and latest name per session and read only what was appended, or skip a transcript whose size and time are unchanged.

Evidence: `docs/research/hub-services-cpu-profile.md`.
