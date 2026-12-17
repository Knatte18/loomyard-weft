```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F3 change set against its sibling code, docs and cross-references.

Finding sets left unchecked: none.

- **LOW**, the `Run` change in `internal/sandboxhub/runner.go`: two sibling descriptions still promise status and outputs for every run, although an ended context now yields an error with neither.
  - `internal/strandbroker/handlereffects.go:26-27` says `runSandbox` "answers the child's status and outputs. It waits for the child's end; ctx's end asks the child to end first."
  - `pattern/PATTERN-strand-broker.md:72-73` says "it answers the child's exit status, standard output and standard error." Line 85 (a stopping daemon ends its children and waits on them) still holds, but does not say what the caller is answered.

F2: a search for other broker verb lists found no stale one. `docs/overview.md` now names `broker-sandbox` at both sites, and the lists in `strandbroker` and `PATTERN` already include sandbox.

F1: both callers of `sandboxhub.Run` pass the error through unchanged. The lost-exchange text at `internal/creelengine/brokercall.go:86-89` covers a different case (the child runs on) and does not contradict the new message.

Throwaway repositories created: none.

Tool calls:
1. `git grep` for broker verb lists: it failed on the pathspec syntax; my context held no repo-wide search.
2. `git grep` for descriptions of the sandbox child: it failed the same way.
3. `git grep` for broker verb lists, corrected: same need as call 1.
4. `git grep` for descriptions of the sandbox child, corrected: same need as call 2.
5. Read `PATTERN-strand-broker.md` lines 1-14 and 66-92, and `brokercall.go` near line 85 (plus a grep for `endedError`): my context showed only single grep lines of the first two.
