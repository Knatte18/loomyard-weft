```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (commit `fac583bad` plus the `summary.md` edits).

Sets left unchecked: none. I checked the F1 and F2 "not available" sites, the F5 call ids, and the F3 command difference together with its twins.

1. **MEDIUM**, `docs/research/bench-tier-times-neve-septim.md`: the new fourth weakness bullet ("but not the rest of `lymnet`") and the added Finding 2 sentence ("`lymnet` packages the earlier call did not test").
   - Both overstate what is new. Code now in other `lymnet` packages was in main-module packages that the 2026-12-08 list ran.
   - Git renames since 12-08 include `internal/farmlisten` → `lymnet/farmcaller`, `internal/farmwire` → `lymnet/farmlang`, `internal/gateslot` → `lymnet/farmlisten` (part) and `internal/testkit/releasekit` → `lymnet/testkit/netkit`.
   - The 12-08 command lists `./internal/farmlisten`, `./internal/farmwire` and `./internal/gateslot`.
   - `lymnet/internal/*` dates from the 12-17 module split (`7e9da9515`). The 12-08 list held `lock`, `fsx`, `gitexec` and `proc`, though I did not trace whether the new packages were copied from them.
   - A sound wording: the second command runs the `lymnet` module, part of whose code the earlier call tested as main-module packages; how much of its time is new work was not measured.

2. **LOW**, `_lym/landing/summary.md`: the comparison sentence "one run on each side and with a tree that has since grown" was left as it was.
   - The doc now also names the second `go` command over `lymnet` as a set-up difference, and the summary omits it.

3. **LOW**, `_lym/landing/summary.md`: the title "Report whole-tree tier 0 and 1 times on Neve and Septim" no longer covers the table, which now has a tier 2 row for Neve.

Tool calls:
- `git log -M --diff-filter=R` into `lymnet/`: my context did not show where the `lymnet` packages came from.
- A grep of the 12-08 run record's command, plus the creation commit of `lymnet/internal`: my context showed only the farm names from that list.
