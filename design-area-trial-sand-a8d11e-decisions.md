# Decisions from the third tenter trial on lyt, cs and sbone

`area-trial-sand-a8d11e-decisions` · Note · feature

Report: docs/research/area-trial-sandboxes-round-3.md. Findings that ask for a decision: (2) tenting-dotnet-nuget-denied: should the shipped agent policy grant a NuGet cache; (3) tented-stuck-writer-no-revive: how a blocked fixer or waiting writer is recovered; (5) drift-defer-parent-only and (7) trial-writer-task-profile. Step 3 is red on cs and sbone, so a rerun after (2), now that (8) is built, is the open question; shuttle.tenting is on in lyt only, turned off in cs and sbone for the red step 3.

Built since the report:

- Finding (1), the missing host git policy: d6867fced refuses a tented start without an approved policy; turning the switch on is still accepted, and lym installs no policy.
- The capture start limit of finding (2): f2aade569 stops the tenter check starting a process per file and leaves the limit unchanged; a capture start against a large git object store has not been timed since.
- Finding (4), the shared-shortname refusals: e5fc0e183 makes them name the way forward; no `lym` verb removes a hub.
- Finding (6), drift-config-stale-reinterpret: 42fdabfad makes hub reconcile remove the retired `{skip_file}` arguments from drift commands and flag to the hub orch a command it cannot rewrite safely; it was not run against a real hub's `drift.yaml`.
- Finding (8), an approved host git policy refusing a tented commit: the cause was `lym` being replaced while tenter started. 1886d6e76 starts a check or `gitexec` shell start again in that case, and gives an approved policy with a missing layer its own refusal. A session's own start in a pane, at launch or revival, does not retry; the task `tenting-approved-followup-6eea60` holds that.
