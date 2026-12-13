---
round: 2
focus:
  - "In internal/planglyph (repo.go, delta.go), when the git runner handed to quarry.WithGitRunner gets an error from gitexec.Run that is not a *gitexec.GitError (a freeze refusal, the git floor error, an exec error), do Delta and EncloseAt return it to their callers on every path, including a per-file `show rev:path` that quarry v0.7.0 turns into a DeltaEntry.Refusal while DeltaGit succeeds?"
  - "What does the caller in internal/runplan/postbatch.go do with each error Delta can now return: does a runner failure stop the batch as the git floor error does, while git's own rejection of a bad revision still reads as ErrQuarryUnavailable?"
  - "If state is kept across runner calls in internal/planglyph, is it scoped to one opened repository and safe whether or not quarry calls the runner concurrently, and do the doc comments on Delta and EncloseAt describe the errors they return?"
  - "Do the comment above CheckFloor in internal/gitexec/gitexec.go and the matching sentence in internal/gitexec/doc.go agree with each other and with the function's actual callers?"
---

The entries follow the sites a change for runner failures and the `CheckFloor` comment would touch.
