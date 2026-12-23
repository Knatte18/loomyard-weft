```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of this round's fix change set against its surroundings and sets.

Sets left unchecked: none. F4 and F12 I checked against the parent's own greps in context. F11 is a single site.

1. LOW. `pattern/PATTERN-peer-join.md:48`, a member of F10's set that the fix left as it was. F10 is about docs and pattern files still calling what a machine says of itself an offer. The line reads "admits only for an offer that names the machine the login asked for", which is the same `Offer` sent over the join's SSH login. The review named only `docs/gate-farm.md:60` and `pattern/PATTERN-network-module.md:41`. The other "offer" hits in `docs/` and `pattern/` are release offers, run slots, ordinary English or research records.

2. LOW. The new `FarmAll` branch of `uncoveredRefusal` in `lymnet/farmserve/peers.go` names a step that cannot work for a blocked peer.
   - `roleRefusal` (`peers.go:81-88`) does not look at `policy.Blocked`.
   - `RunEntry` and `holdForward` (`lymnet/farmserve/entry.go:44` and `:100`) reach the branch through it.
   - A block removes the peer's entry, so a forward held by a blocked peer now ends with "which it holds no link with; way forward: two joined machines of one tailnet link by themselves, so see that `lym peer list` … lists <peer>".
   - A blocked machine never links by itself. The step would be `lym peer block <peer> --remove`, as `blockedRefusal` says.
   - The old text (the `--farm-for` list) did not lift a block either, so only the new sentence's claim is wrong.

No other findings. In F6's set, the other `FarmForCommand` callers (`block.go` `joinsNaming`, `runs.go:53`) only build a list for a machine that does not cover every sender. F7's `docs/gate-farm.md:187` link words still hold.

Tool calls (5):
- grep for `roleRefusal`, `uncoveredRefusal`, `blockedRefusal` and `FarmForCommand` callers: the parent had not listed every caller.
- grep `docs/` and `pattern/` for `--farm-for` and link words: the F6 and F7 doc twins were not in context.
- grep for "offer" in docs, patterns and package docs: the parent's F10 search covered only `pattern/` and `docs/gate-farm.md`.
- grep for `SSHOnly` and `.Linked` readers, and for kill or stale-feed wording: the F2, F7 and F8 siblings were not in context.
- sed of `internal/peercli/block.go` and `lymnet/farmserve/entry.go`: neither function body was in context.

No throwaway repository created.
