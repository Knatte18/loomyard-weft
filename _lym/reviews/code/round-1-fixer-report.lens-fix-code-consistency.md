```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F5 change set agrees with its callers, docs and twins.

**Sets left unchecked:** none. I did not rerun a separate search for F4, because `markBuildDown`'s two writers (`update.go:67` and `:233`) were already in context. A farm that takes no releases cannot have a pin or a refusal, so both writers are covered.

**Findings**

1. **MEDIUM** — `internal/gatecli/doc.go` (the new "It replaces in the same way…" sentence) and `docs/overview.md` (the new "It replaces in the same way…" lines).
   - "In the same way" points at the sentence before it, which says a listener with an active run is left to drain.
   - A same-binary listener awaiting the release does not drain when `ReplaceLeave` is chosen. Nothing in `ListenerDrain` covers this state.
   - The new `farm.go` help correctly says "with an active run it is left as it is". The two docs need the same clause.

2. **LOW** — `lymnet/farmcore/doc.go:7`.
   - It still says a replacing start will "start it, end and start it, or leave it to drain".
   - The fix changed the `ReplaceLeave` comment to "leaves the live listener as it is", and added an end-and-start reason that leaves the listener on the installed binary and config.

3. **LOW** — `lymnet/farmlisten/run.go:25`.
   - The `ReplaceListenerVerb` doc describes the verb as replacing "a listener of another lym binary".
   - It now also replaces a same-binary listener whose farm awaits the release. The old text already left out the config cases.

4. **LOW** — F3's set is wider than the three sites the review named.
   - The `internal/gatecli/farmchoice.go:3` file header still says a farm-host call "has the peers alone".
   - `lymnet/farmcore/route.go:48` (`FarmAsked`) still says such a run "waits for a peer whatever the finishes".
   - The `noLocalCandidate` doc at `farmchoice.go:313` says this machine "is no candidate" when the host is farm.
   - None of the three mentions the release-gate exception.

**Tool calls**
- grep for listener-replacement wording: my context held only the sites already edited.
- grep for farm-host and release-key descriptions: needed to rerun F2's and F3's searches.
- `sed` of `route.go`, `farmcore/doc.go` and the `farmchoice.go` header: those lines were not in my context.

I created no throwaway repositories.
