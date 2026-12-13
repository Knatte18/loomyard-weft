---
verdict: BLOCKING
findings:
  - id: F14
    severity: BLOCKING
    class: design
    location: _lym/plan/02-gitexec-real-git.md#RealGit
    summary: "RealGit recognises a shim directory only under the shim root computed from the caller's own LYM_STATE_HOME, XDG_STATE_HOME or HOME. A tented program that moves HOME or XDG_STATE_HOME and runs git therefore gets the shim's own script back as the real git: a pass-through execs itself forever, and a lookup spawns the shim recursively. Every gitexec spawn (card 2) and the shim's gitexec reads (card 8) rely on it."
    fix: "Make the shim script recognisable without the environment. In card 1 add under Create `plan:internal/tenting#GitShimScriptHeader` -> `const GitShimScriptHeader = \"#!/bin/sh\\n# lym git shim\\n\"`, in internal/tenting/gitshim.go. In card 9, gitShimScript opens its script with that constant (list it under Uses), and TestForAgent_FillsTheGitShimDir expects it. In card 2, RealGit also skips any PATH entry whose `git` file opens with the constant, whatever the shim root resolves to (list it under Uses); keep the root skip, which D2 asks for. Add TestRealGit_SkipsEveryShimDirectory rows: a shim directory first on PATH, written under one state home, with XDG_STATE_HOME then set elsewhere, and again with HOME and XDG_STATE_HOME unset; both answer the plain directory's git. Checked with validate-plan --overlay: no new blocking finding."
  - id: F15
    severity: BLOCKING
    class: design
    location: _lym/plan/08-gitshim-run.md#realLookups
    summary: "The Repo lookup is one rev-parse with --show-toplevel, and card 7 has a failed lookup print its error and run nothing. git 2.53.0 exits 128 for --show-toplevel outside a work tree, and gitexec's safe.bareRepository=explicit refuses a bare repository found from the cwd. So branch, tag, symbolic-ref, update-ref, fetch, push or gc in a bare test repository fails instead of passing through, against D3."
    fix: "In card 8, `realLookups`' Repo returns an error only when git could not start. On a `*gitexec.GitError` it answers the CommonDir from the first stdout line when git printed one (RunWithEnv returns stdout beside the error), with Toplevel and Prefix empty, and otherwise a Repo with an empty CommonDir. In card 7, state that Read passes a call whose CommonDir is empty or is not the code store's; a code store call with an empty Toplevel stays refused by the toplevel rule. Add a TestRead row where a Repo with no CommonDir running `update-ref` passes, and a TestRun_RunsTheHooksAndForwardsOrPasses row where `git symbolic-ref HEAD refs/heads/x`, run as the shim in a bare repository under the test's temp directory, succeeds."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

The fixes for the previous round's findings are all in the plan.
Two defects remain, both in how the shim finds and calls the real git.
`lym loom validate-plan --overlay` with `{}` reports only informational findings.

### [BLOCKING] A moved HOME or XDG_STATE_HOME makes the shim call itself

**Location:** `_lym/plan/02-gitexec-real-git.md`, `RealGit`; `_lym/plan/09-tenter-shim-grant.md`, the script

**Issue:** `RealGit` skips PATH entries under `tenting.GitShimRoot()`, which card 1 defines from `standalonestate.UserStateDir()`.
`internal/standalonestate/standalonestate.go` resolves that directory from the calling process's `LYM_STATE_HOME`, `XDG_STATE_HOME` or `HOME`.
No non-test code sets `LYM_STATE_HOME`, and the agent policy keeps `HOME` and `XDG_STATE_HOME`, which any program may change for its children.
The script card 9 writes, `exec '<lymBinary>' gitshim "$@"`, sets none of them back.
So `HOME=/tmp/h git status` in a session with no `XDG_STATE_HOME`, or a test suite that sets `XDG_STATE_HOME` to a temp directory and runs git, computes another root.
The first `git` outside that root is the shim script itself.
A state directory that does not resolve, as under `env -i PATH="$PATH" git`, "skips no entry", with the same result.
D2 says every git spawn inside a tent "never reaches the shim".

### [BLOCKING] The repository lookup fails in a repository with no work tree

**Location:** `_lym/plan/08-gitshim-run.md`, `realLookups`; `_lym/plan/07-gitshim-reading.md`, Reading (D3)

**Issue:** Card 8 runs `rev-parse --path-format=absolute --git-common-dir --show-toplevel --show-prefix` for every subcommand in the table.
Card 7 says "`Read` answers an error only when a lookup fails; the shell prints it and runs nothing."
Run in the code store's own `.git` directory with git 2.53.0, that command prints the common dir, then `fatal: this operation must be run in a work tree`, and exits 128.
A bare repository has no work tree either.
The move to `gitexec.RunWithEnv` also adds `-c safe.bareRepository=explicit` (`internal/gitexec/confine.go`, `fixedOverrides`), which takes a bare repository only when `--git-dir` names it.
D3 says "Every other repository passes through untouched: `.scratch/` repositories, test repositories under TMPDIR, the records worktree and Bolt, and any other checkout."
No planned row covers it, since `TestRead` fakes `Repo` with literals and the tier1 rows use non-bare repositories.
