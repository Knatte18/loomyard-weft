# Admit a worktree's confined-out state in PATTERN-lym-files

`PATTERN-lym-files` placed every never-tracked file of a worktree under `.lym`,
and its machine-wide section took only facts of the machine.
A confined session is granted its worktree, `.lym` included,
so a file there that lym runs or trusts outside the confinement would let the session run code unconfined.
The reed launch scripts already sit under the per-user state directory for that reason,
and landed with a `Pattern-Departure` trailer naming this pattern.

This change amends the pattern so the rule covers that placement:

- `PATTERN.md`'s entry line and the background's summary line add a worktree's state a confined session must not reach to what sits under the user state dir.
- The Durable and ephemeral state rule admits it as an exception to `.lym`, and a new bullet says why.
- The Machine-wide state rule takes it, and a new bullet sets its layout:
  one directory per anchor, named by `standalonestate.Hash8` of the anchor's path,
  its path among the guarded paths a confined session's start refuses a write grant to,
  and deleted at the worktree's teardown.
- The reed launch directory bullet states its placement as a case of the rule instead of as an exception.

## Design decisions

- **The section keeps its heading.**
  The Machine-wide state section takes the new kind of state under its existing heading, so links to it stay valid.
- **The departure is dropped in the docs only.**
  The earlier commit's `Pattern-Departure` trailer stays in history, since commits are never rewritten;
  the pattern text no longer frames the reed placement as departing from it.
- **No code changes.**
  The reed launch directory already meets the amended rule: `lymdirs.ReedLaunchDirName` names it,
  `shuttleengine` guards it, and teardown deletes it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
