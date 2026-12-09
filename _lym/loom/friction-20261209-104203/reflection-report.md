# Reflection report

Filed https://github.com/Knatte18/loomyard/issues/428: the tier-0 purity guard matches `gitexec.Run` as a raw substring and flags `gitexec.RunGit`.

Dropped from `burler-code-r1.md`: the hung `gitexec` test, whose fake `Sleep` did not advance its clock.
That is the task's own test code, not a lym defect.
