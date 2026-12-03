```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 change set (role-autonomy.md lines 179-185 and the summary.md bullet) for code correctness.

The fix changed no code and added no test, so there is no function, branch or test to run. I checked the one factual claim the text makes against the `internal/dobbyengine/triage.go` lines already in context.

Findings:

- **LOW**, role-autonomy.md "Releasing every other note", the sentence "since the dobby lists every bug note it does not hold as due by then". `postTriage` (triage.go:194) adds a note to `due` only when `now.Sub(note.Created) >= wait` and the note is not in `DueListed`. That is a claim about listing, not about the line being acted on. The probe path also needs `d.probeDue` (triage.go:199), and a note passed over after being listed due stays a note. The text covers this with "held or passed over", so the claim holds and the risk is small. One case remains. A non-held bug note whose line failed to post stays unlisted until a later tick, and the orch may take it here meanwhile. That is harmless, because a bug note old enough to be due is meant to be built anyway.
- **LOW**, same section, "the prime's `beam.triage_wait_h` hours, read with `lym config beam --resolved`". The key exists (`internal/dobbyengine/config.go:119` `TriageWaitHKey`, the config tests show the full name `beam.triage_wait_h`). I did not check that `--resolved` prints it, so this is unverified. If the key were absent from that output, the orch could not read the age bound.

No other findings. The `lym loom validate-description` run returned ok.

Further tool calls: none. Every file I needed was already in context.
