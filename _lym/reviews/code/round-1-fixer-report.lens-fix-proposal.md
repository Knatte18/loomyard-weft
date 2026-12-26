```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as proposed.

**MEDIUM**: `docs/gate-farm.md`, the sentence F5 added: "A farm-first call, and a `--gate finalize` call under `auto`, waits at most two minutes for the release and then runs on the sender's machine."

It is false for a kept-off language row, which the same paragraph now names.
- With `keptOff` set, `noLocalCandidate()` is true.
- `DecideRoute` then holds because `!decision.LocalCandidate`, with no `FarmFirstWait` bound.
- `decideRoute` gives the refusal `farmcore.ReleaseWait` through `waitsOutRelease`.
- So a farm-first or finalize call on such a row waits up to 30 minutes and never runs on the sender's machine. This contradicts the paragraph's opening sentence.

**MEDIUM**: the same sentence, its two-minute bound.

"A farm-first call ... waits at most two minutes" states a bound per call. `peerWait()` shares one wait over a call's runs only when `finalizePrefersFarm()` is true; every other run gets `new(time.Duration)`. A plain farm-first call can therefore wait two minutes for each tier run. Only the finalize call is bounded per call.

A wording that covers both: "A farm-first run that may run on the sender's machine waits at most two minutes for the release and then runs there; a `--gate finalize` call under `auto` or `farm-first` waits that long once, over all its runs."

I built no breaking case for the proposals behind F1, F2, F3, F4, F6, F7 and F8.

Extra tool calls: none. I created no throwaway repositories.
