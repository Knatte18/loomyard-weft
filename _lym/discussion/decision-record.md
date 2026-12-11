## Goal

```markdown
## Seen

The doc comment on `pullRequestRecordCommitter` in `internal/loomcli/landingdeps.go` says the function commits and pushes nothing inside a tent.
The function commits there and skips only the push (598567aa0, its To check by hand section).

## Idea

Rewrite the comment to say what the function does inside a tent.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): No test seam: the fix only rewrites a doc comment

Decision: The bug fix rewrites the doc comment on pullRequestRecordCommitter and adds no test.

Rationale: A comment changes no behaviour, so no test can fail on it; the gate's comment lint and line-length checks cover the edit.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
