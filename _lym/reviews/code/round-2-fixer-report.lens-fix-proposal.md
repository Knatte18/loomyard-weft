```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal that the fixer applied as written to `_lym/landing/summary.md` under Design decisions, **Access by name only.**

**MEDIUM: the new sub-bullet still leaves out part of the creel rule's width.**
- Changed text: "the area may make any regular file, directory, symbolic link or fifo in its hub's creel socket directory, where the removed ruleset allowed only make-socket and remove-file;"
- The review asked for the rule's full width to be stated. This sentence lists only the make rights, and the lead-in "grant more than" lets a reader take that list as the whole widening.
- The review's own Issue text says the `write` mask (`1&lt;&lt;16-2`, bits 1 to 15) also lets the area do things the sentence leaves out:
  - remove directories (bit 4);
  - rename across directories (refer, bit 13);
  - truncate (bit 14);
  - write and read files and read the directory (bits 1 to 3);
  - use device ioctls (bit 15).
- It also grants make-char and make-block (bits 6 and 11), which CAP_MKNOD blocks anyway.
- So the sentence states a narrower bound than the code holds, which is what the review faulted the old "a little wider" text for.
- A complete form: "...may make, write, truncate, rename into and remove any file or directory in its hub's creel socket directory (every access right but execute and connect)...".

**LOW: the new sub-bullet runs over the 120-character line limit.**
- Same changed text: the sub-bullet is about 170 characters on one line.
- The prose skill's Line-breaks rule sets the limit at under 120 characters of text.
- The line can split before ", where the removed ruleset allowed only…".
- `lym loom validate-description` passed, so the validator does not enforce this.

Tool calls: none. My context already held the review, the summary as changed and the ruleset lines.
Throwaway repositories created: none.
