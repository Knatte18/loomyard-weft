```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: checking each sentence the fix added or rewrote against the code at HEAD.

**MEDIUM: card 23's claim about `lym slack login` is false**
- **Changed text:** card 23 Intent says "`lym slack login` already refuses from any pane (`paneRefusal`)".
- **Summary:** `paneRefusal` refuses only from a strand's pane or a pane it cannot identify. From a plain shell window of the area hub's server it returns nil. So `login` runs inside an area, reads `ReadCredentials` at `cli.go:312` and writes lym's credential directory, which the area cannot read or write. It fails with no way forward, and no card routes or refuses it.
- **Evidence:**
  - `internal/slackcli/pane.go:37-47`: the `strand != ""` and `unreadable != ""` cases refuse, and everything else falls through to `return nil`.
  - `internal/slackcli/cli.go:275` calls `paneRefusal(c.pane(), false, …)`.
  - Card 17 sends operators to "a shell window of the hub's server" inside the area.

**LOW: card 22 says configengine opens every layer file through the opener, but only `readLayer` is edited**
- **Changed text:** card 22 says "`configengine.Dirs` gains an opener seam … through which configengine opens every layer file; `readLayer` … is the function that opens them".
- **Summary:** configengine reads layer files outside `readLayer` too, with plain `os.ReadFile`, and the card leaves those reads alone. Either narrow the claim to the load path, or name the other reads as unchanged.
- **Evidence:**
  - `internal/configengine/set.go:103` reads the layer file being written.
  - `internal/configengine/overlay.go:47` (`TemplateUnder`) reads a file under the board directory.

**LOW: card 18 says `RootCheck` "never runs", but it runs and sees no area hub**
- **Changed text:** card 18 says "with its cwd in its own hub, so `RootCheck` never runs".
- **Summary:** card 17 makes `RootCheck` the first step of every lym process's root pre-run. The host daemon of a hub without an area does run it, at its own start, and passes because its cwd is not under an area hub. The point stands, but "never runs" is inaccurate; "never meets the area hub" is accurate.
- **Evidence:** card 17's sentence "`areacli.RootCheck`, the first step of the root pre-run … for every verb".

**Checked and holding:**
- `runScopedPlatform` returns `(treeKilled bool, err error)` (`memorycap_linux.go:172`), so the "discards `killed`" sentence fits.
- `stackLayers` calls `readLayers`, which calls `readLayer`.
- A run directory whose lock is held is never swept: `ownerDead` returns false when `TryAcquireWriteLock` fails to acquire (`sweep.go:171-177`).
- `hubregistry.Open` has exactly the four production callers card 17 names.
- `SendReady` and `RelayPostReady` are the `slackBridge` methods at the cited lines.
- `runRelay`'s deps wire `beamSlugs`, `receiverPaused`, `orchProject` and `mentionWindow`.
- A failed spawn becomes `codeConnectFailed` (`outbound.go:370`), so "the worker retries" holds.
- The overview's tier0 sum of 2.6 follows from card 1 dropping to 0.05.

I created no throwaway repository.

Tool calls:
1. One Bash grep and sed over `stackLayers`, `runScopedPlatform`, `paneRefusal`, the `setPresence` callers, `runRelay`'s deps, the `hubregistry.Open` callers, the `slackBridge` methods, `ownerDead` and the outbound spawn failure. My context lacked those bodies and signatures, which I needed to verify the fix's new claims.
