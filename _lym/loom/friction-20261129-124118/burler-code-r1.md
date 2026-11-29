# Fixing code round 1: the F2 fix made its test vacuous

F2's `fix` key moved the only mail assertion to after a watch post, which posts the refusal itself, so the listing test no longer failed without the listing read.
I applied it as proposed and did not run the test with the defect in place; the fix-proposal fork caught it.
