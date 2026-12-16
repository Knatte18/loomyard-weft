---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: "_lym/discussion/decision-record.md:152"
    summary: "D6 opens its roots by names the sandbox's own tented agents can write: the agent policy grants a session write on its whole records worktree, and os.OpenRoot follows symbolic links in the directory name, so a task filed by the caller can replace `_lym` with a link to lym's credential directory and the untented host then prints the tokens; a root at `.lym/` also follows a link from `logs/` to `../shuttle/<run>/login-held.json`, which the Bound refuses."
    fix: "In D6, replace the two sentences on lines 152 and 154 to 155 with this mechanism. The host opens an `os.Root` at the task's records worktree, `<task>-weft`, whose own name lies in the hub directory, which the shipped agent policy grants read only. From that root it opens, at the task's recorded anchor and through `Root.OpenRoot`, one root for each of `_lym/`, `.lym/logs/`, `.lym/loom/` and `.lym/shed/`, never through the code worktree's `.lym` link. It first refuses a `_lym`, `.lym` or admitted subdirectory that is itself a symbolic link. A path then fails when it resolves outside the root it names, through `..` or a symbolic link. Pin it in D6 to the Go documentation: `os.OpenRoot` follows symbolic links in the directory name, and a method of `os.Root` refuses a link that leaves the root. Say in D6's Bound that a directory swapped after the link check still cannot lead outside the records worktree. Correct line 151 to say that both roots are in the records worktree. In the tier 2 smoke criterion, extend the symbolic-link clause with two cases of the same `records` check: `_lym` itself replaced by a link to a directory outside the records worktree, and a link in `.lym/logs/` to `../reed.json`, both refused."
  - id: F11
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: "_lym/discussion/decision-record.md:119"
    summary: "D4 still admits a write of a key whose value lym runs as a shell command: `desktop.window_command` is classified `configengine.CategoryMachine`, which no D4 bullet refuses, and `internal/desktophook/window.go` runs it through the platform shell in an untented lym process, the case the board entry says is refused; the bullets also miss a write of a parent path, so `config loom --unset code` removes the Guard key `code.fixer_fan`."
    fix: "In D4, replace the Executable, Sourced file and Guard bullets (lines 118 and 119) with one admission rule: a `--set` or `--unset` is admitted only when the longest `Categories` entry of the module's `ConfigSpec` that covers the key is `configengine.CategoryNone`, and no entry of another category lies under the key; every other key, one that no entry covers included, is refused. Keep the `creel` and `env` bullets. Keep the Confinement bullet as the one exception: a `--set` that raises a Confinement key is admitted. Rewrite the Rationale to say why a category list is not enough: `desktop.window_command` runs a command and is classified Machine, and Cross-pair keys such as `landing.finalize_fix_max_lines` bound what lands unreviewed. Rewrite the Bound to say that a key added later is refused unless its module classifies it `CategoryNone`, and that Machine and Cross-pair keys stay with the sandbox's orch or the operator. In the tier 0 admission criterion, add to the refused keys a Machine key (`desktop.window_command`), a Cross-pair key and an `--unset` of a parent path of a Guard key. Unverified: that no `CategoryNone` key runs a command; the specs of shuttle, loom, beam, landing, webster, weaver, orch, batten, shed, sampler, ide, slack and models were read and hold none, and those of claude, codex, darn, harden, logger and view were not read for it."
  - id: F12
    severity: BLOCKING
    class: design
    origin: handler
    location: "_lym/discussion/decision-record.md:119"
    summary: "A config value is expanded on the host: `yamlengine.Resolve` replaces an `${env:NAME}` marker with the process environment that `envsource.Build` reads, and `config <module> --resolved` prints the result, so a tented caller that sets a string key to such a marker and reads it back gets any variable of the daemon's environment, which D7 passes to the child and the agent policy's `env.keep` withholds from the tent."
    fix: "In D4, add a bullet: a `--set` whose value holds an `${env:` marker is refused before the child runs, since the host expands it from the child's environment when the config is loaded, and `config --resolved` would print it into the tent. Cite `internal/yamlengine/resolve.go` and `internal/envsource/envsource.go` for the fact. Give the way forward as the sandbox's hub orch or the operator, as for the other refused writes. In the tier 0 admission criterion, add a `--set` value holding an `${env:` marker to the refused writes. Unverified: which string keys' loaders accept an arbitrary expanded value; the refusal holds for every key, so it does not rest on that."
  - id: F13
    severity: BLOCKING
    class: design
    origin: "lens:interactions"
    location: "_lym/discussion/decision-record.md:60"
    summary: "D2's Bound puts the slug after `--` in every row's argv, but for the rows D3 runs in the slug's worktree the slug only picks the directory: `loom resume` and `drift status` take `cobra.NoArgs` and refuse it, and `loom status` reads it as a run id, so as written those three rows fail, and no acceptance criterion drives one of them."
    fix: "In D2's Bound, replace the sentence on line 60 with: the host builds the lym child's argv as the row's fixed verb path and declared flags, then `--`, then the positionals the row's verb takes, which are the payload, or the slug for `tender pause`, `tender resume`, `tender revive` and `drift defer`; for `loom status`, `drift status` and `loom resume` the slug only selects the worktree the child runs in and never enters the argv. In the tier 0 admission criterion, add after the payload-opening-with-`-` clause: the built argv of `loom resume` for a slug, which holds no slug."
  - id: F14
    severity: BLOCKING
    class: design
    origin: "lens:existing-paths"
    location: "_lym/discussion/decision-record.md:97"
    summary: "D3 repairs the child's caller check for `drift defer` alone, but `board queue` on line 86 is dead the same way: `Board.MoveInQueue` in `internal/boardengine/queue.go` refuses every session that is neither the operator's nor an orch's and asks no sandbox permit, while D2 admits only task strands and D7 hands the child that strand's name."
    fix: "Drop the row: remove `board queue` from D3's Writes list on line 86, and add after line 101 that the order of the sandbox's release queue stays with the sandbox's orch or the operator, since `Board.MoveInQueue` refuses every other session. If the writer keeps the row instead, D3 must say that `MoveInQueue` also admits a session the board's `sandboxOwnerRun` check permits, as `checkTaskCreation` in `internal/boardengine/taskguard.go` does, with a failed permit read refusing and naming its cause; add `internal/boardengine/queue.go` and the help of `board queue` in `internal/boardcli/cli.go` to Scope; and add a `board queue` call to the tier 2 smoke criterion."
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
---

# Round 2 review: discussion decision record

All nine findings of round 1 are fixed as they asked.
Five new blocking defects remain, each on a passage the fixes changed.
Two let a tented caller read host secrets, one lets it run a command outside its tent, and two leave admitted rows that cannot work.

### [BLOCKING] D6 opens its roots by names a sandbox agent can replace

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** D6 says `os.OpenRoot` resolves the `.lym` link when it opens the root, and treats the opened root as the boundary.
`go doc os.OpenRoot` says "It follows symbolic links in the directory name", so the boundary is wherever that name points at the time of the read.
`internal/tenting/agentpolicy/grants.yaml` grants a task session read and write on its whole `${records}` worktree, and no `read_only` entry covers `_lym` or `.lym` there.
A caller can file a sandbox task whose agent replaces `_lym` with a link to `~/.local/state/lym/lym-credentials`.
The host, which runs outside every tent, then opens that directory as the root, and `records <slug> _lym/<file>` prints the tokens.
That breaks D6's own Bound and the rule of `PATTERN-tent-exits` that no lym credential is readable from a tent.
The smoke criterion's symbolic link lies inside `_lym/`, so it does not catch this.

The interactions lens found the smaller case of the same fault.
A root at `.lym/` follows a relative link from `logs/` to `../reed.json` or `../shuttle/<run>/login-held.json`, because neither leaves the root, yet the Bound refuses both.

### [BLOCKING] D4 admits a key whose value lym runs as a command

**Location:** `_lym/discussion/decision-record.md:119`

**Issue:** The board entry says: "A config write that sets a key whose value lym runs as a command or a program path is refused".
`internal/desktophook/config.go` describes `desktop.window_command` as "the shell command run after lym opens a window" and classifies it `CategoryMachine`.
`runWindowCommand` in `internal/desktophook/window.go` runs it through the platform shell.
D4 refuses Executable, Sourced file, Guard and lowered Confinement keys and the `creel` and `env` modules, so it admits this write, and the next window lym opens on the sandbox runs the caller's command outside every tent.

Focus item 4 asks whether every key still settable has a stated bound, and it does not.
Machine and Cross-pair keys have none; the comment in `internal/landingshed/config.go` says the attempt and line caps "bound what the fixer lands on the parent unreviewed".
The bullets also cover a key and the paths under it but no parent path, and `configengine.Unset` removes a whole mapping.

### [BLOCKING] A config value can carry the daemon's environment into the tent

**Location:** `_lym/discussion/decision-record.md:119`

**Issue:** `internal/yamlengine/resolve.go` expands `${env:NAME}` in every scalar value.
`envsource.Build` fills the map from `os.Environ()`.
`config --resolved` runs `configengine.Provenance`, which loads through that expansion and prints the result.
D3 admits both the `--set` and the `--resolved` read, and D7 passes every variable but the `LYM_` ones from the daemon to the child.
The agent policy's `env.keep` holds those variables back from the session, so the two rows together undo it for any token the daemon's environment holds.

### [BLOCKING] D2 puts the slug in the argv of rows whose verb takes none

**Location:** `_lym/discussion/decision-record.md:60`

**Issue:** The sentence added for the `--` rule names "every caller positional, the slug and the payload".
`resumeCmd` in `internal/loomcli/resume.go` and `statusCmd` in `internal/driftcli/cli.go` take `cobra.NoArgs`, so both refuse a slug.
`lym loom status [<run-id>]` reads it as a run id and refuses one with no seed.
Resuming a run and reading its status are among the things the board entry asks for, and the plan writer builds the argv from this sentence.

### [BLOCKING] `board queue` is refused for every caller D2 admits

**Location:** `_lym/discussion/decision-record.md:97`

**Issue:** This is round 1's F1 at a second verb.
`MoveInQueue` opens with `if !isOperatorOrOrchSession(b.strandName)` and returns a refusal with no sandbox check.
D2 refuses orchestrators, so every caller that reaches the child is a task strand and is refused.
The existing-paths and walkthrough lenses found it independently.
The other admitted verbs pass: task creation, `tender pause`, `tender resume`, `tender revive` and config writes already ask the sandbox permit, and `drift defer` does under D3's new text.

## Focus verdicts

- Item 1, child guards: `drift defer` is settled by D3's new permit; `board queue` is not (F14).
- Item 2, caller text: the slug is bounded before it builds a path, and `--` stops flag parsing; the argv rule itself is wrong for the worktree rows (F13).
- Item 3, processes left running: the driver loses the foreign strand name, and its sessions start under the sandbox's own policy. No defect at this round's bar; the pushers are listed under Rejected.
- Item 4, config keys: not settled (F11, F12).
- Item 5, `os.Root`: the quoted behaviour matches the documentation, but the root's own name is not bounded (F10).
- Item 6, admission outside a tent and the child's environment: both statements match the code.

Round 1's `drift defer` refusal was raised by all four lenses.

## Rejected

- Write rows push to GitHub against `PATTERN-tent-exits` (lens:bound-breaker, F3): not a violation. The pushes are lym's own background pushes from the host, and a tented session's board writes in its own hub already reach origin that way, through the pusher the dobby starts (`internal/boardengine/spawn.go`).
- D3's sentence that the deferral record names the caller as the run's parent (lens:existing-paths and lens:walkthrough): true, since `deferCmd` discards `callerBy`'s answer and `Defer` writes only `awaited_at` and `deferred`. It is below this incremental round's bar of BLOCKING.
- The detached pushers keep the caller's strand name and outlive the child, which D7 does not say (lens:existing-paths and lens:bound-breaker, F7): true, but no reader was found that goes wrong, so it is below this round's bar.
- D3's Bound omits the run records and the event record that the admitted verbs write (lens:bound-breaker, F4): true, and below this round's bar.
- The `run_settings` fact omits the triage role's exemption (lens:bound-breaker, F8): true, and below this round's bar; the board's triage guard still judges such a strand.
- A numbered orch role places as a task strand (lens:bound-breaker, F9): the lens did not establish that such a strand is ever started, and it is below this round's bar.
- A write of a parent path, and Cross-pair and Machine keys with no bound (lens:bound-breaker, F5 and F6): not raised on their own; F11's rule covers both.
- The subdirectory rule under `.lym/` (lens:interactions, 2): not raised on its own; merged into F10.
