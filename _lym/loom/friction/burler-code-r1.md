# Fixing code review round 1 of the tenter bump

F1's proposed fix put the stand-in login file under lym's temp root, which tenter refuses because the policy grants that root.
The `fix` named the login-file rule as unverified only for reads by a nested start, not for where the file may lie,
so finding this took a read of tenter's protected-file check.
