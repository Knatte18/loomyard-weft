# Prune the autonomy module's forward files and answerer directories

`autonomy-forwards-prune` · Task · enhancement, dobby, cleanup · running · Code-Burler-Review

## Seen

The autonomy module writes one forward file per item under `.lym/autonomy/forwards/`,
and one directory per answerer under `.lym/autonomy/answerers/`, and never removes either.
`internal/autonomyengine/forward.go` writes each forward with `os.WriteFile`;
nothing prunes the directory.
`answerer.go` removes an answerer's directory only on its own path, and the directory still grows.
On the loomyard hub's prime on 2026-12-11 the forwards directory held 438 files since 2026-12-07,
and the answerers directory 49 directories.
`docs/research/bug-hunt-sessions.md` already notes that forward files are never pruned.

## Idea

Remove both automatically, with no operator step:

- A forward file goes once its item is settled, or after a retention bound, whichever comes first.
- An answerer's directory goes once its question is answered or handed on, or after the same bound.
- The dobby's routine sweep, or `lym cleanup`, removes what is past the bound,
  so a module that crashed between write and settle leaves nothing behind for long.
