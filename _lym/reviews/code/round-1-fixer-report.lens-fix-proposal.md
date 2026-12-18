```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F2, F4, F5, F6, F7).

1. **LOW**: `_lym/landing/summary.md`, first paragraph (the F6 sentence). The proposed sentence, applied verbatim, is 121 characters on one line, over the prose limit ("A line of 120 characters breaks the rule; 119 passes"). The text is "These writes are the owner write, a run's status write, the ahead_of write and the machine registration a catch-up makes." `lym loom validate-description` passed, so it does not check this. The sentence's content holds: the landing's done mark (`SetStatusPushed`, `internal/boardengine/board.go:434`) takes the same `writePushed` path and counts as a status write. A fix is to split or shorten the sentence, for example by breaking after "the ahead_of write" with a rewording that leaves two sentences.

I found nothing wrong with the F2, F4, F5 or F7 proposals. For F7, `contracts/specs/loom-final-summary-spec.md:84` names `board` as a valid one-word blast radius.

Tool calls:
- A grep for the pushed-write callers and the blast radius rules: my context did not show the callers of `writePushed` or `pushOwnerCommit`, or the spec for that line.
- A read of `board.go` around `writePushed` and a grep for its callers: my context did not show which path the done mark takes.

No throwaway repositories created.
