```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F2–F5 fix agrees with its sibling docs, callers and sets (fix-code-consistency).

Findings whose set I left unchecked: none. F1 is the parent's decision and not part of the change set.

**1. LOW: `_lym/landing/summary.md`, `## What changes`, first bullet (the twin of F5 was left as it was)**
The bullet says "`git` answers a filter, a glob or magic pathspec, a tree or abbreviated revision, and a repository with replace refs."
F5 added to `internal/gitrepo/doc.go` that git answers any revision other than a full commit name, `HEAD` or a full ref name.
The summary still leaves out short branch names, which `commitOf` sends to git (`internal/gitrepo/inprocess.go:98-112`, the `default` case).

**2. LOW: `internal/gitrepo/doc.go`, the rewritten changed-paths sentences (one fallback is still missing)**
They name a filter, a pattern, a replace ref and the other revision forms.
They leave out a pathspec on a handle that is off a checkout root, which also goes to git.
The `changedPathsInProcess` doc says so (`internal/gitrepo/treereads.go:197`), and the code does it at `treereads.go:202-205`.
The wrapped-handle, ref-backend and environment cases are covered by the lines that follow in the package doc.

The other sets agree:
- **F2:** `ParentTipsRule`'s doc ("Each ancestry answer is asked for only while the relation still depends on it") matches the two split readers. The summary bullet and new design bullet match too, and the remaining `AheadBehind` mentions are about other call sites.
- **F3:** "every `MergeTree` caller in the process" covers every caller.
- **F4:** The "needed no change" wording is gone.
- **Pattern doc:** `PATTERN-gitrepo-client-boundary.md` lists no fallback cases, so it needs no change.

Tool calls (3 of 6), each for text my context did not hold:
- grep for ancestry and ahead-behind wording across code and docs, to find F2's twins.
- grep and read of `treereads.go` and the `changedPathsInProcess` doc, to get F5's full fallback set.
- read of the `PATTERN` entry, `commitOf` and the `changedPathsInProcess` body, to check the fallbacks against the code.

No throwaway repositories created.
