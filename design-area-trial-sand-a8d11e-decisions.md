# Decisions from the third tenter trial on lyt, cs and sbone

`area-trial-sand-a8d11e-decisions` · Note · feature

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md)

Report: docs/research/area-trial-sandboxes-round-3.md. Findings that ask for a decision: (1) tenting-git-policy-missing: should turning the switch on refuse or install the host git policy for approval; (2) tenting-dotnet-nuget-denied: should the shipped agent policy grant a NuGet cache, and the capture start limit rise; (3) tented-stuck-writer-no-revive: how a blocked fixer or waiting writer is recovered; (4) dup-shortname-refusal-no-verb, (5) drift-defer-parent-only, (6) drift-config-stale-reinterpret, (7) trial-writer-task-profile and (8) tenting-approved-policy-refused: why an approved host git policy still refused a tented commit. Step 3 is red on cs and sbone, so a rerun after (1), (2) and (8) is the open question; shuttle.tenting is on in lyt only, turned off in cs and sbone for the red step 3.
