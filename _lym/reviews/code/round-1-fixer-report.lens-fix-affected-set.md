```yaml
lens: fix-affected-set
outcome: reported
```

Findings: no findings.

Unchecked: F1. It is a `decision`-class finding that the fixer doesn't own.

F2: the non-test files in the diff against `main` are `internal/boardcli/serveopen.go`, `internal/pairteardown/claim.go` and two docs files under `docs/research`. The two Go files are the production changes the review named, and both act on the board. The docs files are research notes and affect no behaviour. `**Blast radius:** board` therefore covers every production change.

Tool calls:
1. `git diff --name-only main...HEAD`, filtered to non-test files: the context lacked the full list of changed files, and the F2 premise is a set of production files.
