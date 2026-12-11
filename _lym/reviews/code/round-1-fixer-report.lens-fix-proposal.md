```yaml
lens: fix-proposal
outcome: reported
```

Fork task (fix-proposal lens): challenge the proposals the fixer carried out as written, which are F2, F3, F4, F5 and F6.

**Finding 1: MEDIUM. The F2 text claims a timeout that the code does not guarantee.**
- **Changed text:** `_lym/landing/summary.md`, Design decisions, second bullet: "so the asker's wait ends only by its own timeout until that machine is upgraded."
- **Why it is wrong:** A wait does not always have a timeout. `internal/creelengine/doc.go:309` reads "zero means no timeout". A `post --expect-reply` with no `--wait-reply` registers no call timeout at all. `doc.go:375` says the asker's turn end "stays held", so an expect-reply question can wait with no end.
- **Conflict in the file:** The summary's own opening paragraph says the asker's wait "never ended" in the old-relay case. The new sentence contradicts that.
- **Suggested wording:** "so the asker's wait does not end with the answer until that machine is upgraded."

**The other proposals hold:**
- **F3:** Commit `da4282452` changes the link `weaver/weaver-parallel-study.md` to `weaver-parallel-study.md`, relative to `docs/research/`. The new bullet names `docs/research/weaver-parallel-study.md`, which matches.
- **F4:** `git log --format=%(trailers)` on `df78f8fc0` parses the `Root-Cause:` trailer.
- **F5 and F6:** The new wording matches the code. No sibling text was left stale.

No throwaway repositories were created.

Tool calls:
1. `git show --stat` of `da4282452`, `%(trailers)` of `df78f8fc0`, and a grep of `internal/creelengine` for a reply-wait timeout. My context had none of the commit contents, the trailer parse or the wait semantics.
2. A grep of `internal/creelengine/doc.go` for timeout and wait-reply semantics, plus the diff lines of `da4282452`. The first grep did not show whether a wait has a timeout.
