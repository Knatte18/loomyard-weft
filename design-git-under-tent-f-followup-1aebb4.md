# Run quarry's delta git through lym's git exec core

`git-under-tent-f-followup-1aebb4` · Note · enhancement, git

planglyph.Delta calls quarry's Repo.DeltaGit. quarry's internal gitsrc runs exec.Command("git", ...) itself, so in a task worktree that git runs without lym's config and hooks overrides, and without the tenter freeze that gitexec now applies while a tented start is registered.
A tented agent can plant a program-running config key such as core.fsmonitor, and that git would then run it on the host.
quarry v0.6.0 offers no entry point that takes a git runner or diff text and still derives units, so the fix is for quarry to accept an injectable git command runner.
Then lym bumps quarry and passes a runner backed by gitexec.
The git-under-tent-freeze run accepted this gap as an arbiter ruling (finding F3) and left it out of scope.

The arbiter of run git-under-tent-freeze left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap: quarry's delta read runs its git unfrozen, as the Bound line in internal/gitexec/doc.go states. Keep that line and the summary's bullet. The fix belongs in quarry and goes to a follow-up.
