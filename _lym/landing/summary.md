# Fix stale fixer reply, unformatted edits and early test-count finding

`lym gate test --gate card` had three defects, each fixed here.

**The cold fixer's reply read as current.**
The reply was written before the re-run it is printed after, and could say the run never happened beside passing results.
A line above it now says that it describes the earlier, failed run and the tree of that time.

**A file the cold fixer left unformatted could pass.**
While `gate.format` is true, the source files the fixer's commits changed, and every uncommitted source file,
are now formatted before the re-run, those under `testdata` excepted.
The same applies when a later call waits on a fixer that an earlier run left live.
Rewrites of committed files get their own formatting commit, and uncommitted files are formatted in place and stay uncommitted.
Because every uncommitted source file is included, it can also rewrite uncommitted work that the fixer did not touch.
A source file that a formatter program changes without being asked is written back to HEAD unless it was already uncommitted.
The checks on what the fixer left uncommitted, committed or reverted judge its tree from before the formatting,
and a stray path that the formatting cleaned is not reported.
`gate.format: false` now turns off this formatting too.

**The test-count budget was judged before later cards deleted tests.**
A `card` call over uncommitted work that does not name the plan's last card now prints a notice instead of a finding.
The `card` call over the batch's committed cards judges the count.
"Last card" means the last entry of the plan's card list,
so a plan that is built in another order can have one card's count judged early.

Closes #533
Closes #534
Closes #535

## To check by hand

- A formatting commit that does not land, in `formatFixerEdits` (`internal/gatecli/fixerformat.go`):
  it could leave the rewritten files staged and dirty, failing a passing call and blaming the fixer.
  The code now puts the committed files back, and no test drives that path.
- A source file that a formatter changes unasked, in `formatFixerEdits` (`internal/gatecli/fixerformat.go`):
  it could be left neither committed nor put back.
  The code now writes it back to HEAD, but no test makes a formatter change an unrequested file through this path,
  and whether `rustfmt` rewrites module files of a file it is given was not run.
- No test drives the fixer checks when the tree before and after formatting differ,
  or the tree record written after waiting on a live fixer (`internal/gatecli/detachfixer.go`).

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
