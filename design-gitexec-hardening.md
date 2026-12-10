# lym git calls ignore repository hooks and program-running git config

`gitexec-hardening` · Task · bug, git, fabric · running · Code-Burler-Review

## Why

The study `docs/research/llm-code-run-unconfined.md` (path 9):
every git call lym makes runs outside every tent, and honours hooks and program-running config in the repository.
A hook or config key an agent writes then runs at lym's next commit, merge, checkout, push or `gc`.

## What to build

In `gitexec`, on every call:

- `-c core.hooksPath=<a lym-owned directory outside every worktree and grant>`,
  holding lym's own post-checkout hook and nothing else;
  drop the chaining of a found hook as `post-checkout.user`;
- `-c core.fsmonitor=false`;
- no external diff and no textconv on any diff;
- no filter or merge driver named by `.gitattributes`, and no `include.path`, `core.sshCommand`,
  `credential.helper` or `gpg.program` taken from the repository's own config,
  as far as git's `-c` and environment let lym override them.

Keep what lym itself needs from git config working: the records store, Bolt pushes and the farm tree stream.
