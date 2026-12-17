# Refuse _lym and .lym at a worktree root that is not the anchor

In a hub whose anchor is a subdirectory of the repository, `_lym` and `.lym` belong under the anchor alone.
An agent working from the repository root wrote the change description to `<root>/_lym/landing/summary.md` and committed it, and nothing stopped the write or the commit.
This change adds two guards for that layout.
Each one acts only when the worktree root differs from the anchor.

## Shell guard row

`shellguard.Rows` takes a new `StrayLymDirs{Root, Anchor}` argument.
When `Root` is set, the table gains a `lym-dir-outside-anchor` row (`internal/shellguard/straylymdirs.go`).
It refuses a shell command that writes, creates or moves into `<root>/_lym` or `<root>/.lym`:

- a redirect into either directory;
- `tee`, `mkdir`, `touch` or `truncate` with such a path among its words;
- `cp`, `mv`, `ln`, `install` or `rsync` with such a path as the destination, or as the value of `-t`/`--target-directory`;
- `dd of=` with such a path.

The steer names the same path under the anchor as the way forward.
A remove, and a move or copy out of the misplaced directory, are allowed, since either one clears it.
Directory names come from `lymdirs`.

`shuttleengine.NewRunner` fills the new `Config.StrayLymDirs` when the anchor path and worktree root differ.
Both engines pass it to `shellguard.Rows` wherever they already pass the refuse-raw list:
Claude through `standingDeniesFor`, `shellGuardDenies` and the manifest's `guardCandidates`, and Codex through `guardInputs` and `launchFacts`.
The installed hooks, the deny notice and the launch manifest therefore carry the row on both engines.
A hub whose anchor is its root renders the same table as before.

## Landing check

Finalize now runs `changeStop`, which calls a new `strayLymStop` before the existing autorun check, at both places the autorun check ran (`internal/landingshed/straylymdirs.go`).
It reads the paths that differ from the branch point to the branch head.
For each one whose first segment is `_lym` or `.lym` and that still exists in the worktree, it halts the landing.
The halt names each such path and, as the way forward, removing it with `git rm` (or moving it to the same path under the anchor) and then `lym loom resume`.
As with the autorun check, a parent that already holds the work skips the check.
This catches writes the shell guard cannot see, such as one made by an edit tool.

## Design decisions

- The commit guard is a landing-time check in Finalize, not a commit hook.
  Agent commits reach the branch by several routes: the real git, the git shim, or the broker.
  Every route passes through Finalize before anything lands, and so does a write made by any tool.
- The check reads the net change, like the autorun check.
  A path added and then removed again on the branch does not halt the landing, since nothing at the root would land.
- The shell row matches the root's directories by absolute path only.
  A relative path is read against the session's working directory, which the guard cannot know statically.
  Sessions start at the anchor, where a relative `_lym/...` is correct.

## Tests

- `TestRows_PatternsDenyAndAllow` now builds the table with a root and a subdirectory anchor.
  It gains deny rows for a redirect, a quoted redirect, `mkdir`, `tee`, an `mv` destination, `cp -t`, and a `bash -c` script.
  It gains allow rows for a write under the anchor, a move out to the anchor, `rm -r`, a read, and a sibling `_lymx`.
  It also checks that the description field never trips the row, that no row renders without a root, and that the steer names the anchor's directories.
- `TestCheckTexts`, `TestRows_EngineTexts` and `TestRows_SteersOpenWithWholeCommandRefusal` now cover the new row's texts.
- `TestFinalize_LymDirsOutsideTheAnchor` (in `autorun_test.go`) halts on `_lym/landing/summary.md` and on `.lym/x` at the root, and checks that no parent merge runs.
  It lands a `_lym` path under the anchor, a path the worktree no longer holds, and a `_lym` path when the anchor is the root.
- The other callers of `shellguard.Rows` pass the zero `StrayLymDirs`.

## Merge danger

**Door:** two-way
**Blast radius:** landing
