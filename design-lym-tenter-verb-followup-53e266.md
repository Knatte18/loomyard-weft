# Keep lym's root flags out of the lym tenter subtree

`lym-tenter-verb-followup-53e266` · Note · enhancement, cli

The lym-tenter-verb run accepted that lym's root persistent flags (-v, --envelope, --json, -h) reach the mounted `lym tenter` subtree, which tenter's cli package doc allows, so `lym tenter run --json prog` prints help and exits 0 where `tenter` refuses it with 125. Making `lym tenter <verb>` match `tenter <verb>` exactly needs either declaring those flags on lym's own commands instead of its root, or running the mount under a host parent with no lym root flags, and deciding how a root flag before the mount (`lym -v tenter`) then behaves.

The arbiter of run lym-tenter-verb left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Option (a), accept the inherited root flags: the fixer rewrites the `Mounted tenter command` section of pattern/PATTERN-cli-cobra.md and the `Design decisions` bullet of _lym/landing/summary.md, dropping "with every verb and flag as tenter defines them" and stating that lym's root persistent flags -v/--verbose, --envelope, --json and -h/--help reach the subtree (-v and --envelope are accepted and do nothing there; --json prints cobra's plain help and exits 0 instead of tenter's 125 refusal), as tenter's cli package doc lets a host accept; no code change to the mount.
