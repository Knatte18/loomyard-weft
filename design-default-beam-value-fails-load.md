# A beam value left in the default file can still fail a config load

`default-beam-value-fails-load` · Note · bug, config

## Seen

The board tidy after `p0-is-the-hub-beam-value` (`0ea9c2bf6`) found that a value left in the hub's default `beam.yaml`, because its key does not take a value from that file, can still fail a config load.
Note `beam-move-board-drop-order` covers only the push-order window of the same landing.

## Idea

A key the default file may not set is reported by reconcile and ignored by the load, never a failed load; reconcile's notice names the key and the file to move it to.
