```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out.

no findings

I tried to break the F1–F6 proposals as carried out and found no case that meets the rubric:

- **F1, per-call wait records:** a killed front over-counts by at most its own cap plus grace. The gaps before the record is written (lock wait, claim wait) are bounded and small. `waits/` does not disturb pruning of old runs.
- **F2, fixer wiring and exclusion:** the card fixer's runner and its `Await` read the same anchor and strand name, and the `Await` starters traced in the context are the runner itself.
- **F4, one-way door:** F1's change leaves `request.json` as it was. The call still stands, because another binary reads the new wait records and the timeout setting now counts something different.
- **F3, F5, F6:** nothing found.

Outside my lens: the intro of `_lym/landing/summary.md` still says the deadline moves out by spans in which the strand "had a detached gate call going". It is now the spans in which the strand's own capped call was waiting.

No further tool calls, and no throwaway repository created.
