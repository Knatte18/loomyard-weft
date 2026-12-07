```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set.

1. **MEDIUM**: `_lym/landing/summary.md`, "The quiet notice is left to the nudge". It says the opposite of what the F6 fix does.
   - Evidence: the summary says "The notice's episode key is still kept, so the notice is not raised again."
   - `runNotice` now records no key, and `internal/dobbyengine/doc.go` says the notice "goes on at the first probe tick of its episode at which the nudge would no longer take the stall".
2. **LOW**: `_lym/landing/summary.md`, "Draft offers are checked as they are mailed" and "A waiting agent's held turns are batched". Both are stale after F3, F1 and F5.
   - It says an offer is dropped when "whose task is no longer a draft, or whose project has no draft member left". The code now names only the planned tasks still in draft, and drops the offer when none of those is, even if the project has a new draft member.
   - It says every held-turn notice during a wait is batched. It omits the autonomy-route level condition, and that a notice mailed instead ends the wait and drops the batched one.
3. **LOW**: `internal/autonomyengine/mailbox.go:119`, the twin of the `batchHeldNotice` doc.
   - It still says "a held-turn notice of an agent within its wait is batched instead", with no level condition.
4. **LOW**: `internal/dobbyengine/template.yaml:22`, the twin of the F7 sentences.
   - The `piecer:` comment still says a piecer starts "for each run notice", without the exception for a quiet notice the nudge takes. `docs/overview.md` and `doc.go` now carry that exception.

Tool calls:
- One `cat` of `_lym/landing/summary.md` plus a `grep` over `internal` and `docs` for twin wording: my context held neither the change description nor the other sites that state these rules.
