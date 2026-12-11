---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/tenter.go#guardedPaths
    summary: A missing config.worktree in a git dir the session must write is always reported writable, so every tented launch in a linked worktree is refused, and the refusal's way forward cannot clear it.
    fix: "In guardedPaths, after taking geometry.ProgramPaths(), drop the worktree config path (filepath.Join(geometry.GitDir, \"config.worktree\"), named through dotgit, e.g. by exporting a helper or having ProgramPaths take the existence check) when os.Lstat reports it does not exist. The ground for this: git reads that file only once the common config, which stays guarded, turns extensions.worktreeConfig on, so a missing file runs nothing while the guarded config is read-only. Keep probing it when it exists, where tenter's read_only mount can cover it. Update ProgramPaths' doc line \"A path may not exist\" and the summary to match. Add a row to TestRunner_StartsSessionsInTenter (or assert in the existing hub row) that a worktree whose git dir has no config.worktree does not hand that path to the check, and drop the two config.worktree entries from that row's wantGuarded where the fixture creates none. Unverified: that every hub policy grants write on the worktree's git dir; the task worktree's git dir loomyard/.git/worktrees/tent-policy-probe holds index, HEAD and COMMIT_EDITMSG written by commits, so a committing session needs it."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingrestart.go#tenterAcceptsRestart
    summary: The restart checks pass Launch{}, so a writable engine path is found only after stopForRelaunch has ended the session; the run then ends as died, or the orch watcher ends, against the docs that nothing is stopped for a refused restart.
    fix: "Record the launch's guarded paths in the run's record and probe them before anything is stopped. Add a field GuardedPaths []string, with the json tag guarded_paths,omitempty, to RunState in internal/shuttleengine/rundir.go beside Tented, set it from the launch everywhere Tented is set from a launch (the initial launch's record in run.go, relaunch.go:85, the updateRelaunchRecord closure at accountrelaunch.go:277, and the Open path's record if it writes one). In TentingChanged pass Launch{GuardedPaths: state.GuardedPaths} and in tenterAcceptsRestart pass Launch{GuardedPaths: run.state.GuardedPaths} (read under recordMu) instead of Launch{}. Revert the doc lines that say the engine's own paths are probed at the restart's launch, so the TentingChanged, tenterAcceptsRestart, restartOnTentingChange and doc.go restart paragraph all state that a refusal or a writable guarded path leaves the session running. Add a row to TestRunner_TentingChanged whose run record names a guarded path the check reports in Writable, wanting false and an error naming that path. An older record without the key probes lym's own paths only, as now."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#probeScript
    summary: A dangling symlink at a guarded path is never reported, yet appending through it creates the target; a numbered account's settings.json link to a default directory that lacks the file is such a path.
    fix: "In probeScript, when the walk stops on a path that is a symlink but does not exist ([ -L \"$t\" ] && [ ! -e \"$t\" ]), resolve its target with `readlink -- \"$t\"` (made absolute against the link's directory when relative) and continue the missing-path walk from that target, reporting the original \"$p\" when a file can be made in the target's nearest existing directory. Update probeScript's and Check's doc to name the case. Add a dangling link row to TestConfinement_CheckProbesWrites: a link in the open directory pointing to a missing file in the open directory is reported, and one pointing into the closed directory is not, and neither target exists after the probe."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#probeScript
    summary: The probe judges writability by a create or append that file modes check, so a user-owned 0444 file or 0555 directory inside a write grant reads as safe, though the session can chmod it and write, as tenter allows metadata changes inside grants.
    fix: "In probeScript, for an existing guarded path the shell's user owns ([ -O \"$t\" ]) whose mode denies the write, test whether its mode can be changed: run `chmod u+w` on it, make the same create or append test, and restore its mode at once with `chmod u-w` (the probe changes no content and leaves the mode as it found it); report the path when the chmod succeeds. Under a read-only mount or outside the grants the chmod fails with EROFS and nothing changes. Document in probeScript's and Check's doc that a path the user owns counts as writable when its mode can be changed to allow the write. Add a row to TestConfinement_CheckProbesWrites asserting that, run outside tenter, the closed file and closed directory the user owns are reported and keep modes 0444 and 0555 after the probe, and move the current 'closed' expectations onto a path the user does not own or drop them. Unverified: chmod's behaviour under tenter without the namespaces layer, where Landlock does not refuse metadata changes; there the probe would report every owned guarded path whose mode denies writes."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/tenting/tenting.go#probeScript
    summary: A directory is probed at its own path alone, so a write grant on a subdirectory or file beneath a guarded directory, such as one plugin's install directory or hooks/pre-commit, goes unseen, though the goal asks whether the session can write the plugin tree and the hooks.
    fix: "Two choices for the parent. Accept the gap: keep the probe at the directory's own path and say in the study's outcome, the README entry and the shuttleengine package doc that a grant beneath a guarded directory is not detected. Or build the walk: have probeScript test every directory beneath a guarded directory (find \"$p\" -type d), and every regular file there by append, reporting the guarded path when any is writable; the plugin tree's cache can be large, so the check's time on a real account must be measured against checkTimeout before it lands."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/tenter.go#guardedPaths
    summary: The goal names the records store's config.worktree, and guardedPaths probes only the Bolt worktree's own config.worktree; neither the records store's main checkout's nor the task's records worktree's is probed.
    fix: "In guardedPaths, add the records store's main worktree config, filepath.Join(<Bolt's geometry.CommonDir>, \"config.worktree\"), subject to F1's existence rule, beside Bolt's ProgramPaths. For the task's own records worktree, add its git dir's config.worktree when the runner can locate that checkout; unverified: whether Runner holds the weft worktree's path, since the change description says the runner is told no records checkout. If it cannot be reached without new wiring, name the gap in the change description so the parent can rule it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/tenting.go#checkTimeout
    summary: "checkTimeout's comment still says the check ends \"as soon as its empty shell line does\", but the check now runs the probe script over every guarded path."
    fix: "Reword the checkTimeout comment to: checkTimeout bounds a check's tenter start, which ends once the probe script has tested every guarded path."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/llm-code-run-unconfined.md:19
    summary: The study's outcome and its README entry say every session launch is refused when its policy can write the Claude account's settings or credentials, but a Codex session is probed for the Claude plugin tree alone.
    fix: "In the preamble outcome of docs/research/llm-code-run-unconfined.md and in the matching outcome lines of docs/research/README.md, scope the settings and credentials to Claude sessions: say the launch is refused when its policy lets it write the repositories' git config, worktree config or hooks, the Claude plugin tree, a Claude session's account settings or credentials, Bolt's config directories, lym's install directory or the gate's prebuilt lym binaries."
---

The diff adds the probe the goal asks for and routes every launch, resume and relaunch through it.
Two defects block it.
A missing `config.worktree` refuses every launch in a linked worktree, with no way out.
A writable engine path kills a running session at its restart into tenter.

### [BLOCKING] A missing config.worktree refuses every tented launch

**Location:** `internal/shuttleengine/tenter.go#guardedPaths`

**Issue:** `ProgramPaths` always yields `<git dir>/config.worktree`.
The probe reports a missing path as writable when a file can be made in its nearest existing directory.
A linked worktree's git dir, here `loomyard/.git/worktrees/tent-policy-probe`, holds the `index`, `HEAD` and `COMMIT_EDITMSG` that every commit rewrites, and it has no `config.worktree`.
`extensions.worktreeConfig` is unset in the code repository.
So a policy that lets the session commit lets it create the file, and the launch is refused.
The way forward says to list the path under `read_only`, which cannot work.
tenter's overview says a read-only path that matches nothing is skipped under `missing: skip` or refused under `missing: refuse`, so no mount covers a missing file.
Narrowing the grant stops the session from committing.

### [BLOCKING] A restart into tenter stops the session before the engine's paths are probed

**Location:** `internal/shuttleengine/tentingrestart.go#tenterAcceptsRestart`

**Issue:** `tenterAcceptsRestart` and `TentingChanged` call `checkSessionStart(tenterPath, Launch{})`, so the account's plugin tree, settings and credentials are not probed before anything stops.
`restartOnTentingChange` then calls `relaunchUnderAccount`, whose `stopForRelaunch` ends the session's process (`stop.go:118-131`) before `prepareLaunch` runs the full check.
A writable engine path then fails `prepareLaunch`, and `endFailedRelaunch` (`accountrelaunch.go:371-390`) finalizes the run as died and removes its strand.
On the orch path, `TentingChanged` answers true, and the orch's `Resume` fails at the launch check, so `orchengine/restart.go` ends the watcher.
The new docs say nothing is stopped for a refused restart.
So do the unchanged `restartOnTentingChange` doc and the `doc.go` restart paragraph, and none of them holds.
No test covers the restart with a writable engine path.

### [MEDIUM] A dangling symlink at a guarded path is not reported

**Location:** `internal/tenting/tenting.go#probeScript`

**Issue:** The walk stops on a symlink, but `[ -d ]` and `[ -f ]` are false for a dangling link, so nothing is tested.
An append through the link creates its target: the correctness fork ran it under the host's dash and saw `default/settings.json` created.
`sharedAccountEntries` links a numbered account's `settings.json` to the default directory.
`accountGuardedPaths` hands that link to the probe, and it dangles whenever the default directory has no `settings.json`.

### [MEDIUM] The probe trusts file modes the session can change

**Location:** `internal/tenting/tenting.go#probeScript`

**Issue:** The create and append tests go through the file mode checks.
A guarded file or directory the user owns, inside a write grant, at mode 0444 or 0555, reads as not writable.
tenter's overview states that inside the grants the program changes metadata as it changes content, so the session can `chmod u+w` and write.
The correctness fork confirmed the chmod-then-write under dash.
The `Check` doc and `TestConfinement_CheckProbesWrites` treat a chmod-closed path as safe.

### [MEDIUM] Grants beneath a guarded directory go unseen

**Location:** `internal/tenting/tenting.go#probeScript`

**Issue:** A directory counts as writable only when a file can be made directly in it.
A grant on a subdirectory or file beneath the plugin tree, the hooks directory, the install directory or Bolt's config directories passes the probe while the session can write there.
The change description lists this as a design decision.
The record holds no ruling on it, and the goal asks whether the session can write the plugin tree and the hooks, so the parent decides whether to accept the gap.

### [MEDIUM] The records store's config.worktree is not probed

**Location:** `internal/shuttleengine/tenter.go#guardedPaths`

**Issue:** The goal lists the `config.worktree` of the records store.
Bolt is a linked worktree of the records store (`loomyard-weft/.git/worktrees/_bolt`), so `ProgramPaths` on Bolt gives that worktree's own config file and the store's shared `config` and `hooks`.
It does not give the main checkout's `config.worktree` in the common dir, or the task's records worktree's.
The change description's reason for leaving it out applies equally to the code repository's file, which the diff probes.

### [LOW] checkTimeout's comment describes the removed empty shell line

**Location:** `internal/tenting/tenting.go#checkTimeout`

**Issue:** The diff replaced `checkLine = ":"` with `probeScript`, and the comment on the next constant still names the empty shell line.

### [LOW] The study outcome overstates what a Codex session is probed for

**Location:** `docs/research/llm-code-run-unconfined.md:19`

**Issue:** Codex's `Prepare` names only `setup.PluginTree` as a guarded path.
The outcome texts in the study's preamble and the README entry claim the settings and credentials for every session launch.

## Rejected

- The correctness fork's LOW finding that an unchecked `rm -f` could leave the probe file behind is rejected. tenter's `write` access holds every handled right but execute and unix-socket connect, removal included, so no grant lets the shell make a file it cannot remove.
- The affected-set fork's MEDIUM consistency finding on the stale restart docs in `doc.go` and the `restartOnTentingChange` doc is merged into F2. The fix that probes the engine's paths before the stop makes those docs true again.

## Focus departures

- Focus: "Consider writable files or subdirectories inside an unwritable directory (plugin tree, hooks, config, prebuilt, install dir), and replacing or renaming a path or one of its ancestors." I settled the first half as F5. For renames and replacements, tenter's read-only mounts and pins refuse a rename of the path and of the directories above it with EBUSY. Without the namespaces layer there is no mount, and the probe sees the grant directly. I raised no finding there and ran no tenter start to prove it.
