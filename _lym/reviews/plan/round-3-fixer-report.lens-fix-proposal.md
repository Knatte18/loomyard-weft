```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed, in cards 3, 7 and 8.

**F5 — LOW** — card 7, the intent line "The tented envelope leaves out `fabricCommitted` and `warnings`".
- Summary: a tented `lym webster run` envelope has fewer keys than the in-process one, so a caller that reads `warnings` or `fabricCommitted` sees them vanish inside a tent.
- Evidence: the in-process envelope writes both keys (`internal/webstercli/run.go:157-164`). `runBrokeredWebster` records only four keys and drops the `committed` value (`internal/loomcli/brokerrun.go:137-142`).
- The card states the omission openly, and the host runner would need a wider answer to carry them. This is a real behaviour difference, but it is a stated one and not a defect of the card. The card does not say that the lost `warnings` surface nowhere else.

I found nothing wrong with the other proposals:
- **F1, `GateVerdict` mapping:** the strings `pass` and `fail` match `gateVerdictPass` and `gateVerdictFail`, which `brokerrun.go:156-158` sets. The `Run.StrandGUID`, `Run.StrandName` and `Run.RunDir` accessors exist (`run.go:1154-1279`).
- **F1, `ProbeGated`:** when it joins a live run, rewriting that run's `strand.json` with the same strand is harmless.
- **F3, joined answer:** `tentedStart` answering `proceeded` true with `joined` true matches `brokerrun.go:256-259`. A non-joined done result has no answer, and the card's "any other passed result" clause covers it.
- **F4, deferred note:** the tented `arbiterVerb` runs the resume tail over an envelope the host runner already settled. Making `DeferredNote` and `SettleRulings` answer nothing when `Deps.Brokered` is set is therefore sound. The host runner builds its deps outside a tent, where `Brokered` stays nil, so its own filing is unaffected. The `ArbiterEnvelope` JSON tags at `loomengine/arbiter.go:288-300` match the verb's envelope.

Tool calls (1 of 6):
1. One Bash call that grepped `GateVerdict` and read `brokerrun.go:120-150` and `webstercli/run.go:145-170`. My context lacked the verdict strings, the webster answer keys and the in-process envelope text.

I created no throwaway repositories.
