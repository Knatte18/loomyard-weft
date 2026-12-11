# Say the sandbox board lives in the records repository, not a GitHub wiki

The sandbox docs, `docs/sandbox-hub.md` and `docs/sandbox-howto.md`, said the board repo was the records repo's GitHub wiki,
and asked for the wiki to be enabled and to hold a page before cloning.
`lym fabric clone` reads no wiki: the records and the task board live in the records repository.

The prerequisites now name the two repositories the clone takes, in argument order.
They also state the condition that can refuse the clone: a new records repository must be empty,
because the sandbox tool does not pass `--force-bootstrap`.
The troubleshooting row for a failed clone names these causes, and the Hub layout describes `_bolt/` as a records worktree.
The two mentions of "wiki" in the report triage steps are dropped as well.

## Design decisions

- The docs call it the records repository and do not spell its URL.
  The fabric vocabulary check bans the internal side names in `docs/`, so the URLs are pointed to in `tools/sandbox/main.go`.
- No test is added: only documentation was wrong, and no test pins its wording.
- `tools/sandbox/report.go` still prints "wiki tasks" in its triage hint.
  It is program output rather than documentation, and is left unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** docs
