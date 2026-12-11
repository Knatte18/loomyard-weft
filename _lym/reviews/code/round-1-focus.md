---
round: 1
focus:
  - "internal/tenting/tenting.go probeScript: for each guarded kind (directory, regular file, missing path, symlink including a dangling one, linked entry of a numbered account directory), does 'not reported' mean the session cannot change what lym later runs or reads there? Consider writable files or subdirectories inside an unwritable directory (plugin tree, hooks, config, prebuilt, install dir), and replacing or renaming a path or one of its ancestors."
  - "internal/tenting/tenting.go Check and writableOf: can the probe fail, stop partway, time out or have its output altered and still let the launch go on as if nothing were writable? Also check that the probe leaves nothing behind and holds under the host's sh."
  - "internal/shuttleengine/tenter.go guardedPaths and the engines' GuardedPaths: do the probed paths match every path the record lists, as lym actually resolves them? Check the account directory the session and the user-setup hooks really use (Claude Prepare and OpenLaunch, Codex, account relaunch, an empty config directory), where plugin hooks are loaded from, git data of the code repository, records store and Bolt, the gate's prebuilt binaries and lym's install directory."
  - "Launch paths: does every LLM session launch, resume and relaunch reach checkSessionStart with that session's own confinement and guarded paths while shuttle.tenting is on?"
  - "internal/shuttleengine/tentingrestart.go: TentingChanged and tenterAcceptsRestart pass Launch{}. Do the comments' claims about nothing being stopped for a refused restart hold, and what happens to a stopped session when the engine's own path is writable at its relaunch? Is the changed restart behaviour covered by a test, and do the log and notice texts still fit a writable-path refusal?"
  - "Docs and wording: do the outcome texts in docs/research/llm-code-run-unconfined.md and docs/research/README.md, the package docs, the new doc comments and the refusal message (including its way forward when tenter finds the grants file itself) agree with what the code does?"
---

Seed focus for round 1, set from the diff of commit 77c091277 against the decision record's Goal section.
The record holds no Rulings section, and there is no plan, so the per-card check has no input.
