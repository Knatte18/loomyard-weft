---
round: 2
focus:
  - "Every writer of a hub's tracked config, stencils, specs, markers or rendered pages from the running binary's own content: does each ask `sandboxhub.DevBuildLeaves` or `sandboxhub.RefuseDevBuild` before writing in a hub that is not its sandbox? Look beyond the hub walk, at least at `heddleCLI.saveLocked` (internal/heddlecli/verbs.go), `Replayer.Apply` (internal/heddleengine/replayer.go), `runPreset` (internal/configcli/preset.go) and `runReconcile` (internal/configcli/reconcile.go) with `--apply` and no `--layer`, and settle how the whole set of writers was enumerated."
  - "A dev build cloning a new hub that is not its sandbox (internal/fabriccli/clone.go, `writeCloneHubConfig`): what does the new hub hold afterwards, do its strict config loads such as dobby's `beam.yaml` succeed, do the clone's messages match what was written, and does a recorded ruling admit what it writes, commits and pushes?"
  - "Tests and docs for the dev build refusal: does each refusing verb, `lym stencil sync` included, have a test that reaches it, and do the package docs, help and template comments of the changed verbs and of `sandbox_hubs` say what the code does?"
---
