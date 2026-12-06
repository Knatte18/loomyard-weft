# Measuring a change to the gate's own code before and after

The entry asked for a no-test gate call measured before and after the change, but the change was to `lym gate test` itself.
The installed `lym` runs the old code, and a branch build run against the live hub would become the hub's config writer.
So the after figures could not be taken in the run, and the parent dropped them mid-run.
An entry that measures the gate's own cost needs the after measurement planned as a step after landing, once the new `lym` is installed.
