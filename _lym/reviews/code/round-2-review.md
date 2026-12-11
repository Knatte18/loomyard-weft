---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "ProgramPaths leaves a missing config.worktree out unless the common config turns extensions.worktreeConfig on, so a linked worktree with the extension off is no longer refused; with it on, the refusal's way forward (create the file, list it under read_only) clears it, since tenter mounts an existing read-only path."
  - id: F2
    status: resolved
    answer: "RunState.GuardedPaths is set wherever Tented is set from a launch (run.go, relaunch.go, accountrelaunch.go), and TentingChanged and tenterAcceptsRestart probe it before anything is stopped. The docs name what the pre-stop check cannot probe: an account resolved since the latest launch, or a record written without the key."
  - id: F3
    status: resolved
    answer: probeScript follows a missing link's target and judges that target's nearest existing directory; the probe test's link-open row pins it.
  - id: F4
    status: resolved
    answer: The user-owned branch chmods, retries the write and restores the mode, and reports only a write that then succeeds; the probe test pins modes 0444, 0555 and 0400 kept.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: guardedPaths probes the records store through RepositoryProgramPaths, which names the config.worktree of the main git dir and of every linked worktree's git dir; the hub row of TestRunner_StartsSessionsInTenter pins both.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
findings:
  - id: F9
    carries: F5
    severity: MEDIUM
    class: scope
    location: internal/tenting/tenting.go#probeScript
    summary: "The arbiter's ruling accepts the gap on condition that four places state that a write grant on a subdirectory or file beneath a guarded directory is not detected; none of them does. They are the study's outcome, its README entry, the shuttleengine package doc, and the tenting Check and probeScript docs. Only _lym/landing/summary.md says it."
    fix: "Add one sentence, worded to fit each place, stating that a write grant on a subdirectory or file beneath a guarded directory, such as one plugin's install directory or hooks/pre-commit, is not detected, since a directory is probed at its own path alone. Put it in: the preamble `outcome` of docs/research/llm-code-run-unconfined.md, after the sentence that opens \"for paths 9, 12, 13 and 14\"; the matching outcome lines of docs/research/README.md; the probe paragraph of internal/shuttleengine/doc.go, after \"A path the session could write fails the launch, and no session starts.\"; and both the probeScript and the Check doc comments in internal/tenting/tenting.go, after the sentence that says when a directory counts as writable. Change no code."
  - id: F10
    severity: BLOCKING
    class: design
    location: internal/tenting/tenting.go#probeScript
    summary: "probeScript judges a guarded path that is a symbolic link only by its target, never by the link's own directory. A session whose policy writes that directory can remove the link and put its own file in its place, and the probe still reports the path safe. A numbered Claude account's plugins and settings.json are such links, inside the account directory Claude Code writes."
    fix: "In probeScript in internal/tenting/tenting.go, before the walk over a path's target, check every prefix of \"$p\" that is a symbolic link, \"$p\" itself included (`[ -L \"$prefix\" ]`). Judge that prefix's parent directory with the same test the script applies to a guarded directory: `writes`, then the user-owned chmod branch. Print \"$p\" once when any such parent passes. Ground: tenter mounts a read_only entry at the link's resolved target, and refuses a read_only path that passes through a link in a write-covered directory (tenter docs/overview.md, ResolveReadOnlyPaths). So no policy makes such a link read-only, and with the target mounted the append and create tests stay refused. In internal/tenting/probe_test.go, move linkToForeign (a dangling link in the writable openDir) into the expected Writable list. Its target's directory /etc stays unwritable, so only the new check reports it. Unverified: that the test fails once the new check is removed again. Add a sentence on links to the probeScript and Check doc comments and to the change description's probe bullet. In checkSessionStart's refusal in internal/shuttleengine/tenter.go, add to the way forward that a link in a directory the policy writes cannot be made read-only: narrow the write grant over that directory, or replace the link with the file or directory it names and list that under read_only. Unverified: the operator's own grants. This hub's Bolt holds no _tenter, but tenter's claude-code template grants read and write on ~/.claude. Under such a grant on the account directory, every Claude launch on a numbered account is refused after this fix until the operator acts."
---

### [MEDIUM] The ruling's statement that grants beneath a guarded directory go unseen is missing from the docs it names

**Location:** `internal/tenting/tenting.go#probeScript`; the study's outcome, the README entry and `internal/shuttleengine/doc.go` too.

**Issue:** The arbiter's ruling `arbiter-r1-5959d9` keeps probing a directory at its own path only.
In return, the fixer states in four places that a write grant beneath a guarded directory goes unseen.
None of the fix commits touches F5.
Here is what each place says at HEAD:

- The study's outcome and its README entry say a launch is refused when its policy lets it write the hooks or the Claude plugin tree, with no caveat.
- The `shuttleengine` package doc's probe paragraph has no caveat either.
- The `Check` and `probeScript` docs define when a directory counts as writable and say nothing of a grant beneath it.

Only `_lym/landing/summary.md`, under Design decisions, names the gap.
The parent ruled F5 in scope, so the finding is carried as `scope` and not `decision`.

### [BLOCKING] A guarded symbolic link in a writable directory passes the probe though the session can replace it

**Location:** `internal/tenting/tenting.go#probeScript`

**Issue:** The probe judges each guarded path by its target only.
It appends to the file or makes a file in the directory, following any link, and for a missing link it walks to the target's nearest existing directory.
It never asks whether the link itself can be removed and replaced.

Inside a write grant, Landlock lets the session unlink an entry and make a new one.
tenter's read-only mounts and pins stop a remove or rename only at the mounted path and the directories above it.
The mount sits at the link's resolved target, never at the link.
tenter also refuses a `read_only` path that "passes through a link in a directory a `write` grant covers" (`docs/overview.md`, `ResolveReadOnlyPaths`).
So an operator can protect only the target.
After that, the probe's append through the link fails with `EROFS` and reports the path safe.
The session can still `rm` the link and write its own `settings.json` or `plugins/` tree there, which the account then loads.

This case comes up on every hub with numbered Claude accounts:

- `linkSharedEntries` makes each numbered account's `settings.json` and `plugins` links into the default config directory.
- `accountGuardedPaths` hands those link paths to the probe.
- Claude Code writes its account directory, and tenter's own `claude-code` template grants `~/.claude` read and write.

The probe test already pins the gap.
`linkToForeign` is a link inside the writable `openDir`, so the session can replace it, yet the test expects it not to be reported.

The focus also asked about renaming or replacing a guarded path or one of its ancestors when it is not a link.
tenter answers that with its mounts and pins (`EROFS`/`EBUSY`) under the namespaces layer.
Without that layer no read-only mount exists, Landlock's grants accumulate down the tree, and the probe's own write test reports the path.
So the link case is the one gap this finding raises.

## Rejected

- Incremental-round rule: none of the following is BLOCKING, and none sits on a hunk this round changed, so none is raised.
  - Codex's `OpenLaunch` sets no `GuardedPaths`. A tented Codex session opened without a prompt is not checked against the Claude plugin tree, whose hooks a later Codex `Prepare` runs.
  - The code repository's other worktrees are not probed. With `extensions.worktreeConfig` on in the code repository, the main checkout's `config.worktree` (the common dir's) goes unprobed, though the records store's are all probed. lym's git also overrides program-running keys, so this is defence in depth.
  - `checkTimeout` can kill the probe between `chmod u+…` and `chmod u-…`. The mode then stays widened, or `.tenter-probe-<nonce>` is left behind, against the docs' "A mode it changes is restored at once". The window is two adjacent commands.
  - The package doc's "the files of the engine's account, such as a Claude account's plugin tree, settings and credentials" reads as if a Codex session's own account files were probed. The research docs scope this correctly.
- A record written before this change runs its engine's account probe only at the restart's launch, after the stop. `TentingChanged`'s doc, `restartOnTentingChange`'s doc and `doc.go` say so, which matches the code.
