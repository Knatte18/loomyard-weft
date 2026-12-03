```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposed changes for F1 and F2 as the fixer carried them out.

no findings

- **F1:** the proposal holds. The marker write and removal sites the parent's grep showed outside tests and `loomengine` all go through `writeMarker` or `removeMarker` in `call.go`. Splitting the proposed sentence in two keeps its claim that writes log attempt, strand and deadline, and that writes and removals log why.
- **F2:** the committed wording differs from the proposal. The proposed "holds until its deadline" would have understated the bound, since `arbiterHolds` holds until `Deadline + noticeReportWait`. The committed "reads as live without that read, and its deadline still bounds the hold" agrees with `inflight.go:28-30` and `notice.go:387`. Changing "Its strand revive" to "The row's strand revive" keeps the inserted sentence from capturing the pronoun.

Tool calls: none; my context already held what the lens needed. I created no throwaway repositories.
