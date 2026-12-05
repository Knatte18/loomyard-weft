```yaml
lens: fix-affected-set
outcome: reported
```

No findings for the five set-premise findings (F2, F3, F9, F10, F1); I left F4–F6 (test, summary) and F8 unchecked, since none rests on a set.

- **F2 and F9, drain-cause text:** every site that names the drain cause already covers the slot count.
  - Covered sites are `farmwire/messages.go:95`, `farmwire/doc.go:114`, `farmserve/handoff.go:3`, `handoff.go:86-87`, `farmserve/doc.go:32`, `serve.go:316`, `scheduler.go:79` (the fixed one) and `gatecli/farmdoc.go:49`.
  - No site was left naming only the handshake version.
- **F3 and F10, `docs/gate-farm.md`:** the doc has no other "next start" or "keeps its count" claim.
  - The only other `gate.farm.slots` mention in `docs/gate-farm.md` is line 187, which is correct as it stands.
  - `gateslot/doc.go:135` and `gatecli/farmdoc.go:39` agree with the new text.
- **F1, `acquireSlot` callers:** there are two callers beyond the fixed one.
  - `run.go:724` and `farmroute.go:569` (`rerunAfterFarm`) keep `e.out` and halt on the returned code, so the envelope is the call's sole output there.
  - Nothing else needs the buffer treatment.
  - `driftengine` and `planglyph` define their own `acquireSlot` and are unrelated.

Calls made (2 of 6 used; no throwaway repository created):
1. `grep` for "another handshake version", "next start" and similar across `.go` and `.md` files. I ran it to enumerate every drain-cause and "next start" site for F2, F3, F9 and F10.
2. `grep` for `acquireSlot(` callers. I ran it because F1's premise is about its caller set, which my context lacked.
3. `sed` of `handoff.go:84-90` plus a `grep` for `gate.farm.slots` and `farm.slots`. I read the notice text that the grep in call 1 truncated across lines. I also enumerated the remaining sites that describe slot-count behaviour.
