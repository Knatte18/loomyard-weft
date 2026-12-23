# Stop Code-Review from reviewing the description Describe rewrites

Code-Review spent findings on the change description, and the Describe row then wrote that text anew without reading the earlier one.
What the review added was lost, such as the names of changed tests that no verify call had run.

- The Code-Review rubric and its brief form drop the bullets "The change description", "Merge danger" and "Changed tests left unrun", with the section that listed those tests.
  Both now list the description's text under "Do not flag".
- The rubric still reads the description as evidence about the code: the unrecorded parent correction, and the step that edits the task's own board entry, are unchanged.
- The Describe writer is told the changed tests the latest passing verify call left unrun, and names each one in the description as not run.
- Weaver's plan-level verify now replaces the record of those tests when it passes.
  Before, only the verify gates of the writer and the fix rounds did, so after a rework the list could name tests a later Weaver verify had run.

## Design decisions

- The three bullets are gone without a condition, because every recipe that names this rubric has a Describe row after the review.
  The rubric's leading comment says that a recipe with no such row needs a rubric that reviews the description.
- Two more bullets, on claims of improvement and on measurements that skip the changed path, now cover commit messages only.
  Left as they were, they would still have raised findings on the description's text.
- The `unrun_tests` rubric marker is removed with its last user.
  A hub that edited its own copy of the rubric and kept the marker gets an error at the review until it drops the marker.
- Weaver's verify names no unrun tests when its gate key has scope `diff` or `all`, so its pass clears the list.
  A plan run whose review needs no fix round therefore still gives Describe an empty list, as the review got before.
  The Describe prompt says that `none` is no proof that every changed test ran.
- The code that builds the Describe table moved from `internal/loomcli/wiring.go` to `describewiring.go`, because `wiring.go` may only shrink.

## Tests

No top-level test function is new.
The table test of the regression check in the Describe prompt now covers the unrun tests too, and is renamed for it.
Weaver's test of a verify that passes on its rerun also checks that an earlier list is gone.
The subtest that filled the removed rubric marker is deleted.

## Merge danger

**Door:** two-way
**Blast radius:** loom
