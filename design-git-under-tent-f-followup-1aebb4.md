# Run quarry delta git through gitexec and the tent freeze

`git-under-tent-f-followup-1aebb4` · Task · enhancement, git, quarry · running · Code-Burler-Review

## Seen

`planglyph.Delta` calls quarry's `Repo.DeltaGit`.
quarry's internal `gitsrc` runs `exec.Command("git", ...)` itself,
so in a task worktree that git runs without lym's config and hooks overrides,
and without the tenter freeze that `gitexec` applies while a tented start is registered.
A tented agent can write its worktree's own git admin dir, so a plant such as `core.fsmonitor` that git reads there would run on the host.
The run git-under-tent-freeze accepted the gap (finding F3 of round 1 at Code-Bouncer)
and keeps it named as a Bound line in `internal/gitexec/doc.go`.

## Change

quarry v0.7.0 takes an injectable git runner:
`quarry.Open(root, quarry.WithGitRunner(run))`, where `GitRunner` is `func(root string, args ...string) ([]byte, error)`.
The default stays an exec of `git -C root`; every `gitsrc` call, `DeltaGit` and `EncloseAt` included, goes through the runner.

- Bump quarry to v0.7.0.
- Open every quarry repository lym opens with a runner backed by `gitexec`, so its git takes lym's overrides and the freeze.
- Drop the Bound line in `internal/gitexec/doc.go`.
