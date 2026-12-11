# Listing package sizes for the run-engine bug hunt

A Bash call that listed `internal/loomcli`'s file sizes began with a `cd` into that directory, which moved the session's working directory against the no-`cd` rule.
A second `cd` back to the worktree root put it right; nothing was written in between.
Two of the read-only subagents made the same slip in their first listing call, so the rule may want a mention in the brief such subagents get.
