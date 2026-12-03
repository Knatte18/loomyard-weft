```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. I reran the set searches behind F3, F4, F6, F8 and F10.

Findings I did not check: F14. Its set is the PATTERN background lists, and the fix covers both lists the review names. I did not rerun a search for other PATTERN files that list attach or EndProcess users.

**MEDIUM — card 22, the new relay hub-read paragraph ("The relay's board, beam, pause and config reads … open under the hub root through `OpenBeneath` too", and the search sentence "every hub read in `internal/slackcli/wiring.go`'s `runRelay` deps")**
- **Summary:** the search covers `runRelay`'s deps but not `runRelay`'s own body. The body resolves the prime with `lymcwd.NamedWorktree(hubPath, primeName)`, which reads the prime's recorded anchor under the hub with a plain open. So one host-side relay read under an area hub is still unguarded, against D3. `receiverPaused` reaches the same reader for a beam orch through `lymcwd.NamedWorktree`, and the card now lists it, but the paragraph does not say that this anchor read goes through `OpenBeneath`.
- **Evidence:**
  - `internal/slackcli/wiring.go:374`: `prime, err := lymcwd.NamedWorktree(hubPath, primeName)` inside `runRelay`, ahead of `deps`.
  - `internal/lymcwd/lymcwd.go:101-102`: `NamedWorktree` → `anchorRelOrRoot`.
  - `internal/lymcwd/lymcwd.go:185-186`: `anchorRelOrRoot` → `readRecordedAnchor(hubPath, name)`.
  - Card 22's Edit list names `internal/slackcli#runRelay` only through card 23, which edits it only to skip `deps.Register`.

**Checked and covered:**
- **F3:** every caller of `RequireConfigured`, `RelayLive`, `ReadPresence`, `WritePresence` and `ReadCredentials` outside the relay is either in card 23's new Edit list or accounted for:
  - `starter.ensure` is routed through the verb.
  - `login` already refuses from any pane (`paneRefusal`).
  - `setup` refuses inside an area (card 22).
  - `SendReady` was already on the card.
  - `slackbridge.go:87` sits in `SendReady`.
- **F6:** every `ReadForwarding` and `ForwardingOn` site in `internal/slackengine` is named except `start.go:187`, which is in-area `starter.ensure`, and the card says so. The rest of the `Hub` deps (`Beams`, `Paused`, `Project`, `MentionWindow`) are named.
- **F8:** `hubregistry.Open` has five callers. `claudeengine/machineusage.go:122` is now covered, `machinecli/hubs.go:31` and `:62` are already in card 17, and `slackcli/wiring.go:157` and `creelcli/hubdirectory.go:54` are covered by card 22.
- **F10:** the raw creel `net.Dial("unix")` sites are `creelengine/client.go:102,119,132` (`Client.connect`), `creelengine/server.go:165` (`socketAnswers`) and `creelcli/hubsverb.go:40` (`daemonAnswers`). All three are now in card 22. `reedengine/socketfile.go:109`, a tmux socket probe, is outside F10's creel set.
- **F4:** the eight seam tests in the review's list exist. A broad grep for tests that reflect over `Dirs` matched many config tests, but none of them showed a `Dirs` seam walk beyond the named ones. That rests only on the review's list plus that grep: I did not confirm that no other `Dirs`-reflecting seam test exists.

I created no throwaway repositories.

Tool calls:
1. Grep for `hubregistry.Open` callers, `Dirs`-reflecting tests and raw unix dials: reruns of F8, F4 and F10, which the context held only in part.
2. The function at `creelengine/server.go:165`, `runRelay`'s deps, and seam-marked tests: to confirm the F10 site, rerun F6 and narrow F4.
3. `wiring.go` deps lines, `NamedWorktree`, and the `loomshed` seam test: to see `runRelay`'s remaining hub reads.
4. Grep of `anchorRelOrRoot`: to see whether `NamedWorktree` reads under the hub.
5. `anchorRelOrRoot`'s body: to confirm the read goes through `readRecordedAnchor`.
