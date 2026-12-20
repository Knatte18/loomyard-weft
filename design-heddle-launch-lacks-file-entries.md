# Session launches without heddle file entries when the Bolt checkout stays locked for 30s

`heddle-launch-lacks-file-entries` · Task · bug, heddle, shuttle · draft

Depends on: [`loop-exited-names-finished-step`](design-loop-exited-names-finished-step.md)

Imported from [issue #526](https://github.com/Knatte18/loomyard/issues/526).

## What happened

A step's stderr, quoted in a halt note, shows a session launching without its heddle file entries:

> level=WARN msg="heddle: the file entries cannot be read, so the session launches with its passages and the launch manifest lists no heddle file entry; way forward: inspect the store with `lym heddle list`"

with the error:

> error="the Bolt checkout stayed locked for 30s, so heddle.json was not read; way forward: run `lym heddle render` again"

## Why it is abnormal

The agent starts with part of its context missing, and only a WARN line records it.
A lock held for 30s on the Bolt checkout also points at a holder that runs too long or a lock that is never released.
The note does not show which.

## What to do

Find what holds the Bolt checkout lock for that long.
Read `heddle.json` without that lock if possible, or retry before launching a session without the entries.

Provenance: test-cut-dobby-batten/loom-halt.md
