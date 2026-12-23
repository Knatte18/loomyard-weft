```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added to the decision record holds against the code at HEAD.

**Findings**

1. **MEDIUM: D5, new Bound: "A change of a setting D12 lists lapses the approval, so it takes effect only on the operator's renewed word."**
   - This does not hold for the spot-check numbers. A lapsed approval stops only two things in D12: "Without a valid approval `lead` refuses, and `next` hands out pilot blocks only."
   - `sample`, `verdict` and `finish` have no approval condition, and neither does D17's new list.
   - Case: every block is settled, `set` raises the error limit, and `verdict` passes the area under the loosened limit. No renewed word was needed. This is the case F9 was about.
   - To hold, `sample`, `verdict` and `finish` must also refuse without a valid approval.

2. **MEDIUM: D15, new pause paragraph: "It interrupts a lead's running turn and leaves the lead's pane, and the end of the pause tells the lead to carry on."**
   - This is false for a lead in its usual state, with its turn ended while background workers run.
   - `internal/tenderengine/doc.go`, section Pause: "A session whose turn ended with background work is sent no key and is listed under `background`." Section Resume gives the line only to "each session it interrupted".
   - Such a lead gets no Esc and no carry-on line, and the pause sends nothing that stops its workers. The record should state this case. The coordinator's first step after a resume still covers it.

3. **LOW: Acceptance criterion D8, D9: "a build of the change runs in that hub alone."**
   - The next criterion, D18, D19, has `lym loom lint-comments` over loomyard's tree "run with a build of the change". The two contradict each other.
   - Limiting the first sentence to the trial's sessions and `rewrite` verbs resolves it.

4. **LOW: D15: "shuttle moves the session to another account, or waits the limit out when it finds none."**
   - The switch also moves nothing when the worktree's account setting is not auto. `accountswitch.go`: "Only a run whose worktree's account setting resolves to auto switches [...] a letter, a setting that does not resolve and an unnamed worktree report false and wait."
   - A failed switch is neither moved nor waited out. `accountrelaunch.go` handles it "as it is without a switch".

5. **LOW: D10 Bound on `settle --ended`: "what it writes later is reported as unexplained."**
   - D10 defines an unexplained file as one "no transcript explains". The still-running worker's own transcript shows its later Edit and Write calls, so by that definition the file is explained.
   - The Bound should say instead that `next` refuses the block while the file is dirty, or that a transcript of a released claim explains nothing.

**Checked and holding**
- `doc.go` share: 123 of 225 have more than 40 comment lines, so "more than half" holds.
- `lym quarry move` exists at HEAD (`internal/quarrycli/move.go:38`), though the installed binary's help did not show it.
- The verb exemption works for `sampler-done` and `lint-comments`, since both are string literals in `internal/loomcli`.
- These also hold:
  - rows combine by AND
  - `MergeIn` commits a clean merge at once
  - trailers go on the records side only
  - shuttle refuses an output file that already exists
  - a resume stays on the recorded account
  - the audit's write paths
  - the `<synthetic>` entry's shape
  - the scribe quotes
  - `lyt` is in `creel.sandbox_hubs`
  - `lym sandbox` has no `rewrite` row

**Not verified:** that rustfmt is the only formatter that rewrites files it was not given. I found nothing against it.

**Tool calls**
- Counted `doc.go` comment lines and looked up `lym quarry move` and the verb literals. The count was only the reviewer's, and the other two were not in context.
- Read shuttle's usage-limit handling, since context held only the load-turn half.
- Read `internal/tenderengine/doc.go`, since context held only the overview's summary of a pause.
- Searched for the `quarry move` verb at HEAD, since the installed binary's help omitted it.

No throwaway repository was created.
