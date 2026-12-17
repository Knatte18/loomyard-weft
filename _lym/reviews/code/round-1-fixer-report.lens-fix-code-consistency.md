```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1, F3 and F4 fixes against their surroundings.

Unchecked finding sets: none.

Findings:

- **LOW** — `_lym/landing/summary.md`, "What changes" list: it does not mention the new behaviour the F4 fix added in `internal/strandbroker/handler.go`, where `logGitServed` now logs a `stderr` attribute on a non-zero exit.
  - The attribute applies to every brokered git operation (stage, reset, records and board included), not only a policy-refused commit.
  - The fix's two new summary lines sit under the "policy check moves" decision and cover only the refusal order and the lost `git: ` prefix.

The rest agrees:
- **Figures:** the searched `.go` and `.md` files under `internal`, `docs`, `contracts` and `cmd` hold the host figures only in `internal/gitshim/doc.go`. Summary line 51, about the 201 ms, still matches it.
- **Served log:** the line in `internal/strandbroker/doc.go:82`, "one Warn line", stays true.
- **`git: ` prefix:** the claim matches `internal/gitshim/run.go:90`.
- **Candidates not taken:** together with the existing bullets, the new ones cover the candidates and asks in the entry text quoted in the decision record.

Throwaway repositories created: none.

Tool calls:
1. Grepped for the figures and "three times" across code and docs, to find twins of the F1 text outside the files in context.
2. Grepped for descriptions of the served log, since other docs were not in context.
3. Grepped for the `git: ` prefix, since the shim's `run.go` was not in context.
4. Grepped `internal/strandbroker/doc.go` for log claims and located the board entry's text, neither of which was in context.
5. Grepped the decision record for the entry's full list of asks, since only the review's paraphrase was in context.
