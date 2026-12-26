---
round: 2
focus:
  - "internal/gatecli/farmchoice.go, `placeTier` and the methods `farmPinned` and `noLocalCandidate`: after a failed restore, which calls are refused and which run on this machine, including a language row this machine keeps off with host `auto`? Does that agree with `placeRun`'s doc comment and internal/gatecli/farmdoc.go?"
  - "lymnet/farmcaller/nugetrestore.go, `restoreProject`: when `dotnet restore` exits 0 but writes no `obj/project.assets.json` beside the project (for example under `UseArtifactsOutput`), what does a pinned or finalize gate report, and does the way forward it names actually clear the refusal?"
  - "internal/gatecli/farmchoice.go, `farmDependencies` and its caller `placeTier`: which errors other than `*farmcaller.UnrestoredError` can reach a pinned call, such as an unreadable lock or assets file, and where does that call then run?"
  - "internal/gatecli/farmchoice.go, `restoreProjects` and `farmDependencies`: what is reported when the restore is ended by its time bound, and how often does a failing restore run within one call that has several tier runs?"
  - "lymnet/farmcaller/nugetrestore.go, `restoreProject` and `hasCurrentRestore`: can the modification time set on the assets file make a project read as restored when its project file was edited while the restore ran?"
  - "Do the docs match the behaviour of the diff: docs/gate-farm.md on which calls are refused after a failed restore (including a `--gate finalize` call with no `--host`), internal/envconfig/doc.go on the switches a gate run forces, and lymnet/farmserve/doc.go on what a .NET run's settings turn off?"
---

The entries follow the restore path that the change adds and the documentation that describes it.
