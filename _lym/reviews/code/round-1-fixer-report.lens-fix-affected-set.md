```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for F1, F2 and F4 cover every member of their sets, rerunning each finding's own search. The sets are the literals of the operator post words, the old `severe halt` opening, and the readers of the legacy memory key.

**Findings**

- **LOW** — `internal/slackengine/knockoffmention.go:38` and `internal/creelengine/slackpost.go:39`.
  - Summary: the old opening is a literal in two packages. `legacyKnockOffPrefix` is `OperatorPostPrefix + "severe halt "`, and creelengine's `slackKindPhrases` has `{"severe", "halt"}`.
  - F1 asked for each post word to be written once. Both copies are deliberate legacy entries, and F2 asked for them.
  - They have no shared constant and can drift apart, but a drift only loses the mention or the slug for old-build senders.
  - Optional: export a `LegacyKnockOffPhrase = "severe halt"` constant from creelengine and build both from it.

No other findings. Each set held:

- **F1.**
  - Outside the constant block, no non-test Go file writes `[operator]` or any of the five post words as a post phrase.
  - The `"knock-off"`, `"held"` and `"released"` hits elsewhere name unrelated concepts:
    - `hubevents.KindKnockOff` is an event kind.
    - `stopclass.ActionKnockOff` is a stop action.
    - The `GateSpan*`, `Verdict*` and `Reason*` values are enum values.
    - `creelengine/journal.go:37,40` holds the journal event names.
  - `internal/loomcli/circling.go:76-77` writes `"[operator] held"` inside way-forward message text. It is prose, never parsed as a slug.
  - `slackengine/doc.go:53` and `dobbyengine/doc.go:284` are doc text only.
- **F2.** The only reader of the relay's mention header is `knockOffHeader`, called from `outbound.go:212`, so one change covers it. Other `severe halt` hits are:
  - the `heddleengine` glossary line, which bans the term;
  - `docs/research` files;
  - `hubevents.legacyKindKnockOff`, the deliberate legacy event kind.
- **F4.** `LegacyKnockOff` and `adoptLegacyKnockOffs` appear only in `state.go`, which holds both the read path and the write path. So the same adoption rule covers both.

**Left unchecked:** the review's other searches, such as role-text rendering from `watcher.go:210`. They fall outside this lens's tool-call cap.

**Tool calls**
1. A grep over Go and docs for the post-word literals and for `severe halt`, `{"severe", "halt"}` and `severe-post`. My context holds only the files I was shown, not a repo-wide search of these sets.
2. A grep for `LegacyKnockOff`, `adoptLegacyKnockOffs`, `knockOffHeader` and `KnockOffPrefix` usage outside `state.go`, for the same reason.

I created no throwaway repositories.
