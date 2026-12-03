# Run halts on a comment lint finding the timed-out cold fixer had fixed but not committed

`halt-on-fixed-uncommitted-lint` · Note · bug, loom, lint

Imported from [issue #383](https://github.com/Knatte18/loomyard/issues/383).

## What happened

A Darn-Write run halted `blocked` on a one-line comment lint finding that the cold gate fixer had already fixed in the worktree.

Timeline of the fixer spawned for that finding (UTC):

- 12:02:55 spawned, with a report listing one `wrapped break` finding and no test failure.
- 12:03:02 edited the one comment, without committing.
- 12:03:04 ran `lym gate test --gate darn-write`, which failed on tests outside the report.
- 12:04 to 12:32 investigated and repeated those tests and edited product and test files, with the comment fix and the later edits uncommitted.
- 12:32:55 stopped on timeout, before writing a reply.
- 12:32:56 the gate arrived again and reported the same comment finding (`loomshed: verify gate found comment line findings ... attempt=8 count=1`). The step ended `stuck`.

The findings file read, with the source line left out:

```
The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. ...

## Cold fixer reply

The cold fixer ended without a reply (timeout); any change it left uncommitted is in the worktree.
```

The halt reason was `gate did not pass after 3 attempts`. After `lym loom resume`, the next session committed the leftover edits.

## Why it is abnormal

- In `internal/loomshed/verifygate.go`, the comment lint runs over the committed range and returns before `verifytree.Verify` reaches its dirty-tree check. The gate therefore reported a finding that was fixed in the worktree, and named no dirty path.
- The fixer spent its whole time budget on failures its report did not list. Its prompt states no time budget, and nothing made it commit the reported fix before widening the work.

## What to do

- Check for a dirty tree before the comment and headroom lints, or name the dirty paths beside the lint findings.
- Tell the cold fixer to commit each reported fix before it runs a wider gate, and tell it its time budget.
- Say how a fixer should treat a test failure outside its report: record it in the reply and stop, or fix it within a stated bound.

Provenance: task slug `farm-language-seam`, note `loom-halt.md`.
