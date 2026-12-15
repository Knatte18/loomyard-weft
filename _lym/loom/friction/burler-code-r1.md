# Fixing the code review of round 1

The branch reached review with the guard tests that replay tmux recordings failing: reed's status bar had changed and the recordings had not been written again.
The first `--guards` call of the fix round reported it, although no finding touched reed.
The fix round re-recorded them from real tmux in a commit of its own before it could commit anything else.
