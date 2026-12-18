# Fixing the round 1 code review of the farm release swap-back

An sshd test on the branch was already failing on this machine, and the farm run skips it, so it had passed unnoticed since the login became the forced command.

Gate waits dominated the round: slots were held by other worktrees' tier2 runs, and two budget findings (`cmd/lym`, `internal/gatecli`) failed runs whose tests all passed, on packages where the round changed a list entry and a comment.
