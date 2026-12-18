```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: challenging the reviewer's proposals the fixer carried out as written (F4, F5, F3).

**[BLOCKING] F4: the keep-every-item rule makes the outcome false after part 4**
- **Changed text:** `_lym/discussion/decision-record.md` D9 now says "Every part, part 1 included, edits only its own items of the outcome, keeps every item another change wrote". The second D9 Review criterion now says "after every part, no item another change wrote is removed or reworded".
- **Case:** Commit `502e78fd4` writes the outcome as one item. Quoted word for word: "the recommendation to cut the production git layer's lookups was acted on by `git-lookups-in-process`, which reads repository config and remote URLs in process; the template and per-package restructures are still open."
  - Part 4 may not reword that item, so after part 4 the outcome still says the template restructure is "still open". Part 4's own item says it was acted on in all seven packages, so the outcome contradicts itself.
  - If part 1 lands before `502e78fd4`, the item another change wrote is "open; nothing has yet acted on the study." The rule makes part 1 keep that sentence beside its own item, which is false.
  - Parts 1 to 3 are each "another change" to the parts after them. Part 4 therefore may not turn part 1's "this task's parts are acting on" into a finished statement, and parts 2 and 3 may only append to it.
- **Evidence:** the `502e78fd4` diff shown earlier, and `PATTERN-research-preamble` as the review cites it: the outcome lists what was done, each item with its slug or commit.
- **What the rule should protect:** another change's claim, while still allowing the rewording of status phrases that this task's own parts make false. One example is "the template … still open".

**[LOW] F5: the new D2 Review criterion checks only the copy path**
- **Changed text:** "D2 Review: the copy path of a two-origin template in `internal/hubforge/template.go` starts the same git commands as before the change".
- **Case:** D2 also changes the template build's board check to "follow the board's own upstream in that origin". That check runs on the build path that every two-origin registration shares, including `internal/battencli`'s existing ones.
  - The measured `internal/battencli` criterion that was removed covered both build and copy.
  - The replacement covers neither the build path nor the fold, so a change to the git commands of a two-origin build passes review unseen.
  - The cost of such a change is once per binary, so it is small.
- **Evidence:** decision-record.md D2, the sentence starting "The template build's check that the board's HEAD is its branch's tip".

**Checked with no finding:**
- **F5's sleep allowance:** it matches `SleepSlack` (`3 * math.Sqrt(base+1)`, internal/gateslot/baseline.go:85).
- **"`processes` falls by at least as much":** in both of the review's runs, `processes` minus `git_calls` is stable (`internal/pairteardown` 9 and 9, the other packages 0), so this bar is not exposed to the same chance failure.
- **F3's census filter:** it matches the study's Method layer rule.

No throwaway repository was created.

Tool calls:
- Searched for and read the review's two run records, for their `processes` figures: my context held only the `git_calls` and `sleep_seconds` the review quoted.
