# Fixing code review round 1: tests already failing on the reviewed tree

The reviewed tree had failing tier0 tests in `loomcli`, `landingshed`, `partsparser` and `shedrecipe`,
left stale by commit 99412d148.
The review ran the gate on a list of packages it chose, so none of them showed, and no finding names them.
They surfaced only when the fixer ran the gate over packages its own edits reached, and then over the whole diff.
A review that runs the diff-scope gate without naming packages would have raised them.
