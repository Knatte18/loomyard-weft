```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it, and each decision to its changes (lens code-scope).

**Decisions** (the answer key is a decision record alone)

- G1, the board entry's goal: `--help` on `lym reed attach` prints the help and starts nothing. The added entry A1 amends this and says no change is made for it.
- A1, `Added after Discussion (parent, 2026-12-16)`, has five parts:
  - A1a: no change for `--help`.
  - A1b: attach refuses any positional word, `help` or a word after `--`, with a usage error before it boots or attaches anything.
  - A1c: one test row in `cmd/lym/exitcode_test.go` pins the refusal and fails first.
  - A1d: the false line in `docs/research/area-trial-lyt.md` is corrected.
  - A1e: the correction says the reported attach was most likely the operator's own client.

**Changes and the decision each traces to**

| Change | Traces to |
|---|---|
| C1 `internal/reedcli/attach.go:49-50`: `Args: cobra.NoArgs` and its comment | A1b |
| C2 `cmd/lym/exitcode_test.go:101`: the row `reed attach -- --help` | A1c |
| C3 `cmd/lym/exitcode_test.go:106`: `t.Chdir(t.TempDir())` for every row | Forced by C2: without the fix, the row would run attach in the real worktree |
| C4 `cmd/lym/exitcode_test.go:86,88`: two doc comment lines | Forced by C2 and C3 |
| C5 `internal/reedcli/doc.go:35-36`: the refusal sentence, with "It execs" rejoined | Forced by C1: the package doc describes attach's behaviour |
| C6 `docs/research/area-trial-lyt.md`, last finding: first two sentences | A1d, A1e |
| C7 same bullet, the sentences on positional words and the refusal | A1b and A1d: they state what the verb did and now does |
| C8 the report's preamble `outcome` | Forced by C6: `PATTERN-research-preamble` requires it in the same change |
| C9 `docs/research/README.md:371-372`: the index outcome | Forced by C6, same rule |

**Decisions and the changes that build them**

- G1: none needed, because A1 overrides it. `--help` already returns before argument validation and the pre-runs.
- A1a: honoured, as no hunk touches `--help` handling.
- A1b: C1. Cobra's `ValidateArgs` runs before any persistent pre-run, so the refusal precedes resolving, booting and attaching. It covers both the bare word and a word after `--`.
- A1c: C2, with C3 and C4. It is one row, as asked. Without `NoArgs`, the row would get "not a git repository" instead of "unknown command", so it would fail first. I derived this from the code and did not run it without the fix.
- A1d and A1e: C6, with C7 to C9.

No change lacks a decision, no decision lacks a change, and the commit has no `Pattern-Departure:` trailer to judge.

**Findings:** none.

**Tool calls:** none. **Throwaway repositories:** none.
