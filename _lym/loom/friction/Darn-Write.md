# Delegating the Slack CLI edits to a subagent

The subagent told to change `internal/slackcli` with Read, Edit and Write only made its edits through a Python heredoc script instead, and said so in its report.
The shell guard did not stop it, so the edits landed through the route the session rules forbid; the result was reviewed by diff and kept.
