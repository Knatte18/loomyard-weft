```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1–F4.

No findings.

I traced these cases by reading the code in context:
- **`StopFinishedStrand`:** a finished run, an unfinished one, an already terminal record, no record, a failed record write, a brokered runner, and a second call, including a re-attach after a mid-merge refusal. Each behaves as its comment says.
- **`StopEnded`:** both callers hold, and fakes without the capability fall back to `StopStrand`.
- **`firstStart`:** an absent, corrupt or unparsable record and a zero `end.StartedAt` all give the intended start.
- **Tests:** the new assertions failed with their code broken, per the red-check output. The "unfinished" and "terminal" rows pin fallback behaviour, so they are expected to pass without the fix.

One note outside my lens, for the consistency check: the webster reclaim and cleanup paths still use plain `StopStrand`. A helper that wrote its output but whose wait was interrupted before it ended is therefore still not recorded when reclaimed.

I made no tool calls and created no throwaway repositories.
