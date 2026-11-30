# Burler fix, code round 1: a red-check break reached a commit

An Edit whose text ended in a trailing space wrote `return!state...`, so the restoring Edit did not match.
I had sent the commit in the same message as that restore, so the broken `skip.go` was committed (`cd1d63b4f`) and needed a follow-up commit (`173dbd603`).
Restore a red-check break in its own step and read the diff before committing.
