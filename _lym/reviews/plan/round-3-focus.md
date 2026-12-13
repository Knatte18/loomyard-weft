---
round: 3
focus:
  - "Real-git resolution: in `_lym/plan/02-gitexec-real-git.md` (`RealGit`), the card defining `tenting.GitShimRoot()` (card 1) and the shim script card 9 writes in `_lym/plan/09-tenter-shim-grant.md`, does every git spawn inside a tent reach a real git and never a shim directory, when a program changes or unsets `HOME`, `XDG_STATE_HOME` or `LYM_STATE_HOME` for its children (`internal/standalonestate/standalonestate.go` resolves the state directory from them)? Check too that whatever marks or skips a shim directory is shared by the writer of the script and by `RealGit`, and that a planned test reaches it."
  - "Repository lookup: in `_lym/plan/08-gitshim-run.md` (`realLookups`, `Repo`) and `_lym/plan/07-gitshim-reading.md` (`Read`, Reading D3), what happens to a listed subcommand run in a bare repository, inside a `.git` directory, or outside any repository, given that `rev-parse --show-toplevel` fails without a work tree and `internal/gitexec/confine.go` `fixedOverrides` adds `safe.bareRepository=explicit`? Check that every repository other than the code store passes through, and that no code store call gets past a rule because a lookup field is empty."
---

Both entries cover the shim's path to the real git, where the plan is due to change.
