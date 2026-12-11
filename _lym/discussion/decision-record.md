## Goal

```markdown
The tenter hub's `lym-agent` test policy names placeholders beyond the four lym fills today.
lym passes only `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir`, each as `tenter run --set name=value`,
and only when `_tenter/grants.yaml` declares it (`internal/tenting/tenting.go`).
It sets no `TMPDIR` for a tented session, and creates no directory a policy names before a session starts.

## Fill every placeholder tenter's policy uses

Fill these too, each from a value lym already holds:

- `git_dir`: the worktree's git directory (`dotgit.Geometry.GitDir`).
- `records` and `records_git_dir`: the records store, which is Bolt's checkout and its git common directory.
- `account_dir`: the session's Claude account config directory.
- `lym_bin_dir`: the directory of the lym binary the session runs.
- `tenter_bin_dir`: the directory of the tenter binary.
- `lym_temp`: `lymtemp.Dir()`.
- `creel_dir`: creel's flag directory.
- `tmpdir`: a per-session temporary directory under `lym_temp`, which lym creates and sets as the session's `TMPDIR`.

Create each directory a declared placeholder names before the session starts, such as `.lym/gate/prebuilt` and `.lym/farm`,
so a policy grant never points at a missing path.

## Probe lym's per-user state directory

lym's own git hooks directory (`internal/gitexec/confine.go`) and reed's launch scripts live under the per-user lym state directory,
and lym's unconfined programs run them.
The launch probe (`internal/shuttleengine/tenter.go`) does not check the git hooks directory.
Refuse a session launch whose tent can write lym's per-user state directory, as for the other guarded directories.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): account_dir left to area-network-policy; placeholder readings follow tenter's lym-agent policy

Decision: Drop account_dir from this run: area-network-policy's decision record D2 designs and fills it at every tenter start, revivals and code runs included, and names this entry's drop. This run fills git_dir, records, records_git_dir, lym_bin_dir, tenter_bin_dir, lym_temp, creel_dir and tmpdir, creates the directories, and adds the state-dir probe. The placeholder readings follow tenter's lym-agent policy over the body's wording: records is the task's records worktree (the anchor, <task>-weft) and records_git_dir its git admin directory; lym_temp is the lym temp root; creel_dir is creel's socket root under it.

Rationale: Two runs filling one placeholder would conflict, and area-network-policy holds the full design. Tenter's policy is what consumes the placeholders, so its meaning wins over the entry's shorter wording.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - tmpdir-per-worktree-not-per-session (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-696837 -->
- Ruled by parent on 2026-12-11, on finding F2: Admit the session directory in PATTERN-lym-files § Temp root as a declared PATTERN change, landed in this diff: a session directory is created 0700 with an s prefix, is never swept, is taken as its root's like a run directory, and may be handed to a child that outlives its starter as that child's TMPDIR. Why: the board entry and tenter's lym-agent policy require the tmpdir placeholder, tenter refuses a declared placeholder with no value, and a run directory is swept under the live session.
<!-- /lym:ruling parent-696837 -->

<!-- lym:ruling parent-dfbf2b -->
- Ruled by parent on 2026-12-11, on finding F3: Keep the per-worktree session directory: a revival rebuilds its line from a stored line and has no session identity to key on.
  Follow-up work outside the run, filed as the board note tented-tmpdir-per-session.
<!-- /lym:ruling parent-dfbf2b -->

<!-- lym:ruling arbiter-r2-07161f -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 2 at Code-Bouncer of run tenter-placeholders-state-probe: Keep the per-worktree session directory, as ruling parent-dfbf2b does. A revival rebuilds its line from a stored line and has no session identity to key on. The per-session key and its cleanup are left to the board note tented-tmpdir-per-session, which is already filed.
<!-- /lym:ruling arbiter-r2-07161f -->
