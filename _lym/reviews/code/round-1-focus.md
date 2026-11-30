---
round: 1
focus:
  - "Routing of a record request (contracts/stencils/burler/burler-review-format.md): trace in code what happens to a `decision`-class finding, at every severity and in every review segment that renders this format. Does it reach the run's parent without the fixer first being told to act on it, and does the change description's claim about that routing hold?"
  - "Agreement across the burler stencils: read the new no-message rule in the review format and in burler-step-fix.md against burler-template-fixer.md, the templates and fan stencils that render either text, and the format's own exception for a `fix` carrying a change the reviewer may not reject. Can any seat still be told both to send and not to send a message, or be left with no disposition for such a part, including the one permitted flag on a parent ruling?"
  - "Split findings: where one defect needs both a parent record and a change to the target, do the two resulting findings get dispositions that the fixer report, the verdict and the arbiter can each handle, and does this match the amended board entry's ask to say how such a finding is classed and routed?"
  - "Red-check procedure (burler-step-fix.md): can the fixer carry out each step with what its seat permits and has? Check the `lym gate test` form and tier flag against the real command, how a failing run is told apart from a compile error or a filter matching no test, how restoring is verified when uncommitted fixes share the file, the order relative to the round's other gate and commit rules, and the fallback for a round with no gate or a refused run."
  - "Red-check coverage against the board entry's Part 2: compare which test changes trigger the rule with what the entry asks, including a removed or widened assertion and a changed limit or fixture, and check the reviewer-side unverified wording against the format's existing handling of unverified facts."
  - "Stencil wording and house rules: check the diff for any dropped or contradicted rule, for the leading comment of each changed stencil still describing its content, for docs or specs the repository requires to change with these stencils, and for any test or lint that reads these files."
  - "Commit messages and change description: the amended entry reports defects to be fixed. Check the range's commit trailers against the rubric's root-cause bullet, and check the claims and the Merge danger door and blast radius in _lym/landing/summary.md against the diff."
---

The range is one commit touching two burler stencils, with no Go change.
The record's `No test seam` entry covers the missing test, so the review's weight is on whether the new prose can be followed by the seats that read it.
