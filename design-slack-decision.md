# Decision for slack-only-answerable: what goes to Slack

`slack-decision` · Note · enhancement, slack

The operator settled on 2026-12-24 what goes to Slack at autonomy `full`. This wins over the entry's body where they differ.

| | What | Where it goes |
|---|---|---|
| A | A run's third halt at one row | The orch settles it. Slack gets a post only when the orch cannot settle it |
| B | An agent's question left unanswered, or a standing stall | The orch is chased. Slack gets one post when the orch does not answer at all |
| C | A raddle split waiting for approval | The orch approves it. No post |
| D | A step at the machine, such as a tenter approval or the release of a deploy action | A user note on the board, and part of the overview when the operator is back. No post and no reminder, also when something important stands still until then |
| E | Reminders of what still waits | Only for what the operator can answer in text |
| F | A pull request ready to merge | Posted, as today |
| G | A choice only the operator can make, which a text reply can settle | Posted, as today |

Nothing is posted when work is done or has landed, as today.

A message sent through Remote Control does not end away; a line typed at the machine does.
