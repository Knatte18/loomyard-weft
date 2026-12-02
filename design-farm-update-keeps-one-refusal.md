# The farm update record keeps only one refused build

`farm-update-keeps-one-refusal` · Note · bug, farm

## Seen (2026-12-02)

The Code-Bouncer review of `farm-self-update` rejected it at MEDIUM at most: the farm server's update record keeps only one refused build, so a second refused build overwrites the first.

## Idea

Keep each refused build in the update record, bounded, so the refusal a caller meets names its own build.