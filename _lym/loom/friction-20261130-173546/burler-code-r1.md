# Fixing code review round 1: a red-check break reached a commit

I sent the edits restoring the red-check breaks and the `git commit` in one message. One restoring edit failed on a non-matching string, and the commit ran anyway with the covered line removed. A follow-up commit restored it. The restore needs its own turn, with a diff check and a test run before the commit.
