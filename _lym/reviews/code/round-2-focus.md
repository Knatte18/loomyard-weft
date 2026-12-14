---
round: 2
focus:
  - "In internal/burlerengine/cluster.go, gitTagListsOnly and its call site: does the audit's verdict on a git tag call stay right when the shell may split a word into several (an unquoted variable holding a space, as in X=\"refname v9\"; git tag --sort=$X, or git tag --$X, or a command substitution given as the value of --format or --sort)? Check option words, skipped option values and the words around --, against the splitting set that internal/burlerengine/shellwords.go records, and check that the rows of TestFirstMutatingGitCommand in internal/burlerengine/cluster_test.go cover what the code claims."
  - "Does the git tag sentence in the package doc of internal/burlerengine/doc.go, and the doc comment of gitTagListsOnly in internal/burlerengine/cluster.go, match what the function does, including for an unparsed short-option cluster such as git tag -ln and for a word the shell may split?"
---

The entries cover the diff from `9f75b673558100a8c19f813773db64e7be20a7ca` to `HEAD`.
