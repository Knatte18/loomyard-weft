# Decision for area-enabled-switch: In scope, option (a): rewrite the `Local files` bullet at pattern/PATTERN-config-layers.md:66-67 so that it keeps the area file outside every layer, read only by internal/areaengine from outside the area, and says the hub-wide `area.enabled` switch is the one hub-layer area setting, which internal/areaengine reads with no symbolic link followed. Land that text in this diff, since the board entry asks for the switch in the hub's config.

`area-enabled-swi-ruling-4737cf` · Note · enhancement

The arbiter of run area-enabled-switch ruled finding F2 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: In scope, option (a): rewrite the `Local files` bullet at pattern/PATTERN-config-layers.md:66-67 so that it keeps the area file outside every layer, read only by internal/areaengine from outside the area, and says the hub-wide `area.enabled` switch is the one hub-layer area setting, which internal/areaengine reads with no symbolic link followed. Land that text in this diff, since the board entry asks for the switch in the hub's config.
