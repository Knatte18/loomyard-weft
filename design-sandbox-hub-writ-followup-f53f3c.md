# Refuse sandbox-permitted writes to a hub's creel module

`sandbox-hub-writ-followup-f53f3c` · Task · enhancement, config, creel · running · Code-Burler-Review

A run that writes a sandbox hub only through the sandbox permit may still write that hub's creel.yaml. That includes creel.sandbox_hubs and creel.trusted_hubs, so an owner run can list its own hub there and gain, through the sandbox's runs, the hub-wide config and task-creation writes it is refused on its own hub. The ruling on F4 accepted this gap for the run. Closing it means passing the module name into configcli's hub-write guard from configDirs.refuseHubWrite's callers, and refusing the creel module when the write passes only through the sandbox permit.

The arbiter of run sandbox-hub-writes-from-runs left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Option (a): accept that an owner run can list its own hub in a sandbox's creel.sandbox_hubs and so reach its own hub through the sandbox's runs; the permit guards a mistaken write, not a determined agent, as the sandboxhub package doc states.
