# Build the dev lym statically outside macOS

`dev-lym-static-farm` · Task · bug, deploy, farm

Depends on: [`lym-farm-serve`](design-lym-farm-serve.md), [`farm-release-swap`](design-farm-release-swap.md), [`hub-view-actions`](design-hub-view-actions.md)

Since the farm runs `lym farm serve`, a dev hub sends the farm its dev lym, which tools/deploy builds dynamically linked, while lymfarm was always static (CGO_ENABLED=0).
A farm machine whose C library differs from the dev machine's can then refuse the server.

Idea: in `lymProgram` (tools/deploy/main.go) set `staticBuildTags` and `staticLinkFlags` for the dev lym too whenever `runtime.GOOS != "darwin"`, and update the `DevLym` row of `TestBuildCommand_ProductionLymLinksStatically` and its doc comment.
Measure a static dev build's time against today's.

Seen as finding F2 of lym-farm-serve's Code-Bouncer round 1, whose round passed before the parent's ruling reached it.