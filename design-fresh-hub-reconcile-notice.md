# A fresh clone warns that the build changed what the new hub config means

`fresh-hub-reconcile-notice` · Task · bug, config, fabric · starting · Worktree-Create

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

`lym fabric clone` of two empty-of-lym repositories logged two warnings from hubreconcile: a reinterpretation flagged loom.code.auto_accept and the unset orch.remote_control, then that no notifier is installed so the orch is not mailed. The hub had no earlier values whose meaning could change. A hub that writes its config for the first time should record the reinterpretations as applied and say nothing.