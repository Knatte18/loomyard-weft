---
round: 1
focus:
  - "internal/desktoplauncher/locate.go and every writer of launcher files: does gating Locate alone cover each path by which any build adds, rewrites, retitles or removes a launcher, including the catch-up, the retitling of other hubs' launchers and any Desktop obtained other than through Locate?"
  - "internal/claudecli/machine.go, internal/machinecli/start.go and internal/dobbyengine/launcher.go: under a dev build, what does each verb's result actually say about the launcher (register, unregister, machine start), and is each message accurate for both ErrDevBuild and ErrNoDesktop, including the way forward in ErrDevBuild's text?"
  - "internal/dobbyengine/launcher_test.go: would the DevBuildBesideAnotherHub row fail if the guard were absent, for both the rewrite and the removal, and is its use of the process-global buildinfo.Channel safe beside the parallel rows and the other tests of the package?"
  - "internal/claudecli/operator_test.go and internal/machinecli/start_test.go: do the new assertions exercise the real guard and check that launchers are left unchanged, and do the changed test comments still describe what the tests do?"
  - "Help texts, doc.go files and docs/ prose: is every statement about when a launcher is written or removed still true under a dev build, including passages the diff did not touch, and do the new sentences agree with each other?"
---

Seed focus from the decision record's Wanted and Tests sections and the diff of the two commits. The run has no plan.
