# Run quarry delta git through gitexec and the tent freeze

`git-under-tent-f-followup-1aebb4` · Note · enhancement, git, quarry

Depends on: `qry:git-runner`

## Seen

`planglyph.Delta` calls quarry's `Repo.DeltaGit`.
quarry's internal `gitsrc` runs `exec.Command("git", ...)` itself,
so in a task worktree that git runs without lym's config and hooks overrides,
and without the tenter freeze that `gitexec` applies while a tented start is registered.
A tented agent can write its worktree's own git admin dir, so a plant such as `core.fsmonitor` that git reads there would run on the host.
The run git-under-tent-freeze accepted the gap (finding F3 of round 1 at Code-Bouncer)
and keeps it named as a Bound line in `internal/gitexec/doc.go`.

## Idea

quarry v0.6.0 offers no entry point that takes a git runner or diff text and still derives units.
Two ways to close the gap, the first preferred:

1. quarry accepts an injectable git command runner;
   lym bumps quarry and passes a runner backed by `gitexec`.
2. lym computes the diff with `gitexec.Run` and hands quarry the diff text, through an entry point quarry gains for it.

Either way the Bound line in `internal/gitexec/doc.go` goes once the delta read runs through `gitexec`.

## Status

Option 1 is asked of the quarry hub (creel #7750, 2026-12-13).
This note becomes a lym task once quarry tags a release with the runner:
bump quarry, pass a `gitexec`-backed runner, and drop the Bound line.
