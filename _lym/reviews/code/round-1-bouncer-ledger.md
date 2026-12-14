---
round: 1
ledger:
    - key: git-tag-shell-split-word-passes-audit
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: package-doc-omits-short-cluster-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened two keys.

`git-tag-shell-split-word-passes-audit` (F1): `gitTagListsOnly` in `internal/burlerengine/cluster.go` does not consult the invocation's splitting set, so an option word such as `--sort=$X` can split into an added operand and write a tag while the audit passes it.
It is marked `mechanical` because the finding holds the change's own stated design, erring toward a halt, and spells out the correction.

`package-doc-omits-short-cluster-exception` (F2): `internal/burlerengine/doc.go` does not say that an unparsed short-option cluster such as `git tag -ln` still counts as mutating.
