```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (fix-proposal lens).

Fixed as proposed and challenged: F1, F3, F4, F5, F7, F8, F9, F10, F11, F12, F13, F14, F15, F16. I built no breaking case for any of them beyond the two below.

1. **LOW** — F11, the `ResolveAccount` comments outside adoptcli: they now describe less than adopt does.
   - `takeOverRuns` now calls it for a run whose pair was already local.
   - The header of `internal/battencli/accountpick.go` still says it resolves "the Claude account row of a worktree that batten or adopt makes in a hub".
   - `shuttleengine.AccountKeeper.PickAccount` (`internal/shuttleengine/accountkeeper.go`) still says "PickAccount is for a worktree that is being made on this machine".
   - A takeover over an existing pair makes no worktree, and it drops and re-picks that pair's row.

2. **LOW** — F11, `internal/adoptcli/foreground.go` `takeOverRuns`: a local pair's account is resolved before `TakeOver` brings that pair up to origin.
   - For a moved beam run, `beam.account` comes from the beam pair's own `beam.yaml`, which on this machine can still be the stale copy.
   - A stale number this machine does not register then refuses the takeover, even if origin's `beam.yaml` already names another.
   - A stale value that does resolve writes a stale row. The beam's next launch re-resolves it, so only the false refusal lasts.
   - An added pair does not have this for its own files, since it is built from origin.

Calls made:
- grep of the board packages and docs for prose listing table columns: my context did not show whether F7's new column left such a list stale (it did not).
- grep for `DefaultDenied`: my context did not show whether F13's reworded refusal also covers a module outside the project chain (only `beam` uses it).
- read of the `readmeTable` type comment: it was outside the spans of `render.go` shown (not stale).

I created no throwaway repository.
