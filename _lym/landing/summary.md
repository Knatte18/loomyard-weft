# Count farm-skipped tests in gate test's closing; accept --tier tierN

Three output faults in `internal/gatecli`'s `lym gate test`.

**Farm skips get a line of their own.**
A farm attempt's tests that skipped for a program or host capability the farm lacks were named only in per-tier lines, one line among many.
A test that fails on this machine could then go unnoticed for as long as the farm skipped it.
Each tier run's end now counts the tests its farm attempt skipped, and how many of those did not run on this machine either.
The call closes with one line, after the failed-runs line, counting both:
it says every skipped test ran here, or how many did not, and that the call's verdict does not cover those.

**`--tier` takes the spelling the output prints.**
`--tier tier2` was refused, though summary lines name tiers as `tier0`, `tier1` and so on.
Each `--tier` word is now a number or a tier's name, and any other word is refused naming both forms.

**A carried tier says so.**
A repeat call over an unchanged tree carried the earlier pass with a reuse line that named neither the carry nor `--no-carry`.
That line was missing altogether when the green record named no log.
Every carried tier now prints a line saying it is carried and ran no test, naming the reused logs and `--no-carry` as the way to run its tests again.

Closes #495
Closes #494

## Design decisions

- On a passing farm attempt, the tests the farm skipped already run alone on this machine before the tier passes, under every gate key but upkeep without `--host`.
  The landing gate is one of those keys, so it gets no new rerun step.
  What was missing was visibility: the closing line shows the skip count on every farm-routed call, including the cases where the skipped tests ran nowhere.
  Those cases are an upkeep pass, a failed farm attempt, and a moved run that could not start here.
- A whole-tier rerun on this machine after a farm attempt counts the farm's skips too.
  Only tests that skipped here as well count as not run.
- `--upto` still takes a number only, since neither issue asked for a change there.

## To check by hand

- Run a farm-routed call whose farm attempt skips a test, and read its closing line.
- Run `lym gate test --tier tier0 <pkg>` twice over a clean tree, and read the carried line on the second call.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
