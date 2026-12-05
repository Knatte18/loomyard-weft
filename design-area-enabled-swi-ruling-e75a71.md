# Decision for area-enabled-switch: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area from its next start until its switch is on.

`area-enabled-swi-ruling-e75a71` · Note · enhancement

The arbiter of run area-enabled-switch ruled finding F3 of round 2 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area from its next start until its switch is on.

Follow-up, which the run does not wait on: The operator turns area.enabled on with lym config area --set enabled=true for each hub that already has an area file and should keep it; a later task may add a warning in areaBoot when an area file is found with the switch off.
