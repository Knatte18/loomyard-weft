```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F10 (`probeScript`, its callers, and the new probe test rows).

**LOW**: `internal/tenting/tenting.go#probeScript`, the line `[ "$links" -le 40 ] && to=$(readlink "$next") || { missing=1; break; }`
- **Summary:** if `readlink` fails inside the tent, an existing link's target is no longer judged, so the probe fails open for that path.
- **Evidence:** before the change, an existing link had `-e "$t"` true, so `writes "$t"` followed it in the shell without running `readlink`; only dangling links needed it. Now every link needs it. On failure, `missing=1` leaves `t` at the link's own directory. If that directory is not writable but the target is, the path is not printed.
- **Reach:** this needs a policy or PATH that runs `sh` but not `readlink`, which I have not seen. I read this from the script and did not run it.

Nothing else found:
- **Script walk:** absolute and relative link targets, `..`, a component under a file, a path under an unsearchable directory and the loop's exit status all give the right result.
- **Callers:** the guarded paths I traced are absolute, as the new contract requires, and `_bolt`'s `_lym/config`, `.lym/config` and `.lym/gate/prebuilt` pass through no link.
- **Tests:** per the transcript, both red checks failed on the rows they should.

Tool calls:
- `ls -ld` on Bolt's guarded directories, because my context did not show whether any of them is a link that the new check would report.
