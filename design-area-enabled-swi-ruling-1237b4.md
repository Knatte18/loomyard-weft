# Decision for area-enabled-switch: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area after its next start until its switch is on, and lym area start refuses until then and names the switch.

`area-enabled-swi-ruling-1237b4` · Note · enhancement

The arbiter of run area-enabled-switch ruled finding F8 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area after its next start until its switch is on, and lym area start refuses until then and names the switch.

Follow-up, which the run does not wait on: The operator turns area.enabled on, with lym config area --set enabled=true, for each hub that already has an area file and should keep it.
