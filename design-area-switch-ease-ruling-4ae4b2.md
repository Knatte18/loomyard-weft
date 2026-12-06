# Decision for area-switch-ease: Option (a): from a host shell over an area hub, allow only a plain `lym config area --set enabled=true|false` (no --layer, --unset, --print, --resolved, editor or reconcile). Write the area module's board file through areaengine.OpenBeneath, following no link under the hub, and run no git commit or push from outside the area, leaving the commit to the next board sync. Refuse every other form with a way forward. Add a test that pins the refusal and the no-git write.

`area-switch-ease-ruling-4ae4b2` · Note · enhancement

**Built:** the task `area-switch-ease` landed this ruling in commit 996755770, "Start and switch an area hub from a host shell like a hub with no area".
This note stays only as the ruling's record; the operator may remove it.

The arbiter of run area-switch-ease ruled finding F1 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Option (a): from a host shell over an area hub, allow only a plain `lym config area --set enabled=true|false` (no --layer, --unset, --print, --resolved, editor or reconcile). Write the area module's board file through areaengine.OpenBeneath, following no link under the hub, and run no git commit or push from outside the area, leaving the commit to the next board sync. Refuse every other form with a way forward. Add a test that pins the refusal and the no-git write.
