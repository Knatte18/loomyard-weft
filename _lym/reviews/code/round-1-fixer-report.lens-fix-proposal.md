```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (fix-proposal lens).

1. **MEDIUM**, F5: `internal/gatecli/doc.go:588` and `pattern/PATTERN-test-speed.md:299` still promise a load read before the re-run in a case that no longer gets one.
   - Both say a re-run on this machine is unconfirmed when other work kept half the CPU time busy "just before or after it".
   - Take a farm first run (`result.record.Host != ""`) whose budget re-run falls back to local slots. `busyBefore` stays 0 and only the after-read counts.
   - If other work loaded the host before and during that re-run and ended before the after-read, the result is now a budget finding. Before the fix it was a `rerun-loaded` notice.
   - The reviewer's "the after-read still covers a farm re-run that falls back" is therefore only partly true.
   - The fixer updated the comments in `budget.go` and the text in `summary.md`, but not these two.

2. **LOW**, F7: the sentence added in `docs/dotnet-hub.md` splits two sentences that belong together.
   - It sits between "so the tier's command carries `--no-build`." and "A command without `--no-build` builds again inside its own run".
   - The second of those now follows a sentence about crash reruns. The crash sentence would read correctly after the `--no-build` pair.
   - The added line is also well over 120 characters, although it has a clause break at ", and the rerun's result".

3. **LOW**, F3: the replacement line in `_lym/landing/summary.md` ("The call ran this one package, so its test time is at most …") is over 120 characters. It was taken verbatim from the proposal.

I found no breaking case for F1, F2, F4, F6, F8 or F9.

I made no further tool calls and created no throwaway repository.
