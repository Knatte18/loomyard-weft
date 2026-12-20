---
round: 2
focus:
  - "internal/heddleengine/render.go, `Renderer.read` and `readLayers`, with `loadFile` in internal/heddleengine/store.go: with the Bolt lock held past the wait, what does a render do in a hub with no heddle.json, and in a hub with heddle.lym_override on and no override file? Settle whether passages and file entries both reach the session, and whether an undecodable store is still refused."
  - "internal/heddleengine/render.go, `Renderer.read` and its doc comment: which states can a read without the lock observe while a Bolt pull replays (ActionReplayPick in internal/fabriccore/replay.go resets onto upstream, then cherry-picks; see internal/fabricengine/replay.go and bolt.go), including heddle.yaml being absent mid-rewrite? Settle whether the comment's claims and the code match what can be observed."
  - "The goal asks to find what holds the Bolt checkout lock for that long. Check `Renderer.read`'s `stayed locked` refusal, _lym/landing/summary.md under `The holder of the lock is not named`, and the decision record: is that point either met or recorded as dropped?"
  - "internal/heddleengine/render_test.go and internal/heddlecli/cli_integration_test.go: do the held-lock assertions still fail when the code they cover is broken, and is the override file's term in `readLayers` driven with heddle.lym_override on?"
---
