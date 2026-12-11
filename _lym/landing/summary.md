# Admit confined-out worktree state in PATTERN-lym-files

`PATTERN-lym-files` placed every never-tracked file of a worktree under `.lym`, bar heddle's files,
and gave the per-user state directory only facts of the machine.
A confined session is granted its worktree, `.lym` included,
so a file there that lym runs or trusts outside the confinement would let the session run code unconfined.
Reed's launch scripts already sit outside `.lym` for this reason, as a departure from the pattern.
The pattern now covers that placement.

Only `PATTERN.md` and `pattern/PATTERN-lym-files.md` change; no code does.

## Design decisions

- A worktree's never-tracked state that a confined session must not reach goes under the per-user state directory,
  in a directory `lymdirs` names.
- Each such directory holds one directory per anchor, named by `standalonestate.Hash8` of the anchor's path.
- Each such directory is added to `shuttleengine`'s guarded paths, which a confined session's start refuses
  a write grant to.
- The worktree's teardown in `pairteardown` and reed's `Down` delete the anchor's directory.
- The reed launch directory is described as a case of this rule.

Like the sections it amends, the new text is held by review alone; no test enforces it.

## To check by hand

- In the Machine-wide state section of `pattern/PATTERN-lym-files.md`,
  check that the text does not overstate which write grants get a confined session's start refused.
  The sentence is "its start is refused when a write grant covers the directory that holds that state";
  compare it, and the guarded-paths bullet below it, with the guard in `shuttleengine`.

## Merge danger

**Door:** two-way
**Blast radius:** pattern
