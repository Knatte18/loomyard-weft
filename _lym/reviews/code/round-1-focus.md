---
round: 1
focus:
  - "Enforcement against the table: for each cell that now gives the orch an action at full (internal/stopclass/actions.go: cancel, queue move, adopt, deploy, hub-wide and capacity keys, heddle entries, triage keys, projects, notes, other hubs, intake), does the verb, session guard or hook the orch meets let it take that step at full, and do they still refuse it at off and halts as before?"
  - "Rules left unlevelled: search everything the orch reads (all contracts/orchrole files, the autonomy module's instruction and forward texts, board-policy.md, ly skills, heddle defaults, verb help and refusal text) for rules that still leave a step to the operator without naming off and halts, or that contradict a changed cell."
  - "The decision record says that at full the orch decides every cell of the table itself. Settle how that squares with the cells still reading operator, held or lym at full, and with the sentences added to docs/overview.md and the orch role about them."
  - "The decision record's row list and Idea: is every listed kind of decision covered by a row (halts, Discussion approvals, review escalations, release, mail to other hubs), does the orch prompt state the current level as asked or only point at a command, and is the 'not awaiting' escalation race under Seen in or out of this change?"
  - "'orch, reports' marking: which orch-at-full rows lack it or carry it and why, whether orch cells at halts are affected, and whether the reporting channel the orch role names (its pane) reaches the operator and agrees with the Slack and reply rules."
  - "lym beam autonomy (internal/beamcli/autonomytable.go): check the level it reads against the level the autonomy module applies (beam orch versus prime, per-task run_settings, profile or project chain), the unread and refusal paths, the operator audience annotation for a verb the orch runs, and what tests cover the verb beyond the rendered table."
  - "Safeguards that depended on operator-only wording: at full, check what bounds the newly granted steps in the role text, including the adopt follow-up on paused runs, batten cancel --remove, operator holds or parked entries, and an orch changing keys that govern its own oversight."
---

Seed pass for the two commits since 33ee5cfb. The diff widens what the orch may do at `full`, mostly through table cells and prose, so round 1 should look first at whether the code and the rule texts agree with those cells.
