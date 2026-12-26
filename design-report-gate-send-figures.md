# No verb reports a gate call's send time or packages sent

`report-gate-send-figures` · Note · enhancement, gate, farm

Imported from [issue #564](https://github.com/Knatte18/loomyard/issues/564).

A run was asked to report, for each gate call, the time spent sending and the number of packages sent.
The note says:

> They stand only in the gate's run records, which a run may not read, and no verb reports them, so the report lacks both.

A run that measures the farm cannot get these figures through any permitted path.

What to do: have a lym verb, or the gate's own output, report the send time and the packages sent of each gate call.

Provenance: csharp-farm-trial/Darn-Write.md
