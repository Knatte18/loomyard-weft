# An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing

`creel-inject-external-no-stamp` · Task · bug, creel, orch

Depends on: [`area-trial-lyt`](design-area-trial-lyt.md), [`peer-watch-release-docs`](design-peer-watch-release-docs.md)

Imported from [issue #466](https://github.com/Knatte18/loomyard/issues/466).

**Seen:** `lym creel inject` from an `EXTERNAL` caller typed a line into an orch's pane that claimed to come from another hub's orch, standing in for the operator. Mail from that hub is stamped untrusted, but the injected line carried no `[creel]` stamp. At autonomy `off`, the orch took it for the operator's input and recorded decisions on three runs before it found the sender in `lym creel log`.

**Workaround:** look up an unexpected pane line in `lym creel log` before acting on it.

**Expected:** an injected line carries its sender and trust stamp, as mail does, so an orch can tell it from the operator's own typing.