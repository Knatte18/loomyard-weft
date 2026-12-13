```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (F2, F5, F6, F7, and the parts of F1 taken as proposed).

**MEDIUM: F5, `RunMayWrite`'s new `return filepath.Clean(recorded) == filepath.Clean(hubPath), nil`**
A second clone of a listed sandbox now gets `false, nil`, so the config refusal tells the user to do something already done.
- **Case:** `ly` lists `lyt`, the machine record holds `/a/lyt-HUB`, and a run of `ly` writes hub-wide config in a second clone `/b/lyt-HUB`.
- **What it prints:** `internal/configcli/hubwide.go` (the `!permitted` branch) says "or lists this hub in creel.sandbox_hubs of the session's own hub so its runs may write it". `lyt` is already listed, so that way forward cannot work.
- **Why it is opaque:** nothing names the real cause, which is that the machine record holds `lyt` at another path. The same silent `false` reaches the board refusal.
- **Possible change:** have `RunMayWrite` return an error naming the recorded path when the shortname is listed but the path differs. Both callers already print an error's cause. The `SecondCloneOfAListedSandbox` row would then expect `wantErr: true`.

No other findings for F1, F2, F6 or F7.

Outside this lens: the `internal/creelconfig/` row in `docs/overview.md`, which F7 extended, already said "shortnames of the hubs whose orch this hub obeys". `creel.trusted_hubs` lists repository names (owner/repo), per `internal/creelconfig/doc.go`. The error predates the fix.

Tool calls (1 of 6):
- Grep of `CreelGeometry` in `internal/hubgeom` and `HubPath` in `internal/creelcli`, to check the form of recorded hub paths, which my context did not show. It turned up no mismatch I could confirm, though I did not trace where the daemon's `hubPath` comes from. The command began with a `cd` into the working directory, against the no-`cd` rule; it changed nothing.

I created no throwaway repositories.
