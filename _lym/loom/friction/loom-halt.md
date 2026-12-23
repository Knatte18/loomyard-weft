loom halted failed at Raddle-Write

```
loop-exited: loop cb79b63f71b010e4 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/.lym/shed/peer-one-opt-in/steps/loop.log; step Raddle-Write was in flight under trace a5270127f82fda12; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; step stderr: time=2026-12-23T09:45:48.170+01:00 level=WARN msg="configengine: config file holds keys the template lacks, and no loader reads them" trace=a5270127f82fda12 module=shuttle layer=default file=/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/shuttle.yaml keys=shuttle.tenting way_forward="run \"lym config reconcile --layer default --apply\" from the hub's prime worktree"; stopped shuttle runs: ly:peer-one-opt-in:raddle
status error: shedverbs: step Raddle-Write interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step peer-one-opt-in --until-stop
```

producer: Raddle-Write
state: failed
anomaly: interrupted-stop
history_entries: 1
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/.lym/logs/trace-20261223T084548Z-a5270127f82fda12-3805162.log

history:
- Record-Write / done / 2026-12-23T08:45:46Z
