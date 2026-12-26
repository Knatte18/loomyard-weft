# Settle where the PATTERN texts and the code disagree

Shortening the background files under `pattern/` (`e779db993`) left some mismatches between text and code,
because it was not plain which side was right.
Each is now decided from the code, its history and the reason for the rule.
The peer-join background also gets back rules on who a machine admits that the shortening lost,
and gains two bounds on relay introductions.
No allowlist is widened, and every background file stays within the size cap.

## Mismatches and the side chosen

The text follows the code, stating the exception and its bound, because the code does it on purpose:

- `PATTERN-daemon-wakeups`, shuttle's `Wait`, `lym orch watch` and dobby's loop, which spawn at a fixed interval,
  are exceptions to the backoff rule.
  Each watches live work, where a doubled wait would delay noticing that it ended or stalled.
  The cost is bounded: `Wait` asks reed's status only every few polls,
  `lym orch watch` ends after a bounded run of failed ticks,
  and dobby's loop backs off once no run is in flight.
- `PATTERN-daemon-wakeups`, shuttle's load-turn hold, the peer service's discovery loop and the Windows host's status feed
  are exceptions too.
  The hold has to see an open load turn or a usage limit end, and it backs off after an API error.
  Discovery already waits a minute, and peers come and go in between.
  The feed has to stay fresh, since its readers treat a status older than three minutes as stale.
- `PATTERN-config-layers`: code outside `configengine` may read a layer file to print, rewrite, compare or check it,
  because that concerns the one file's own content and not the config in effect.
  `dobbyengine` also reads it to look up `beam.autonomy_cells`,
  which counts tracked files alone and reports an unreadable one instead of failing.
  Only `configengine` stacks the layers.
- `PATTERN-child-processes`: `lymnet/farmserve` calls `os.Executable` because it may import no lym package,
  and `cmd/testtiming` calls it to run itself again under a memory cap.
- `PATTERN-lym-files`: lym writes no ignore of a lock file's name,
  but an older hub's exclude file may still hide the names in `earlierLayoutLockFiles`.
- The guard step's description in `internal/gatecli/stepsdoc.go`:
  a guard test's tier comes from its `tiergate.Require` or `tiercheck.Require` calls first,
  and from its build tag only when it has none,
  because those calls are where a test declares the tier it runs at.

The text is brought in line with what the code enforces or holds:

- `PATTERN-fabric-boundary`: `internal/configsync` loses its allowance to name the sides in strings and comments,
  and `internal/weftname` imports are held to `weftnameImportOwners`, which is narrower than the owner set.
  The test passes without the wider allowances, so keeping them would only have loosened the rule.
- `PATTERN-cli-cobra`: the packages with no engine of their own now include `claudecli`, `gatecli` and `helpcli`,
  because the list is meant to name them all and left out these.
- `PATTERN-reed-panes`: the rule covers every option `internal/reedengine/doc.go` lists as display only,
  not the wait mark alone, because that `doc.go` already declares them all display only.
  It no longer presents its list of options that Go does read as complete, since Go reads others too.

The rule is right, so the other side changed:

- `buildinfo` must import nothing, and its test admitted the standard library.
  The test now refuses every import.
- `PATTERN-test-only-code` admits no entry for a function whose production caller is not written yet;
  the comment on `testOnlyCodeAllowed` no longer does either.
- A `tier0` test spawns no git, even a call expected to fail; `docs/benchmarks/running-tests.md` no longer allows one.
- The `llmkit` package doc and a comment in `internal/shuttlecli/modelpin_test.go` named a retired `llm` build tag.
- `internal/loomcli/finalize_queue_bisect_test.go` claimed an exception to `PATTERN-test-stand-ins` that does not exist.
  Its comment now says the fake seat engine is not admitted; the fake itself stays, to be fixed separately.

## Who a machine admits

`PATTERN-peer-join` states again which machines run no tailnet discovery, the cap on recorded peers,
what a peer may write about itself, the rules in a WSL distribution,
and the bounds on announcements and on SSH links.
It also gains two rules it did not hold before: an introduction over a relayed link is refused,
and the far end must prove the name and key the relay introduced.

The old claim that a machine with a stale host status dials no one is wrong:
only discovery rounds stop dialling the peers of that status.
SSH peers with no direct link are still dialled, and farm and relay connections beside a held link still open.
The text, `docs/gate-farm.md`, two comments and the stale-feed log message in `lymnet/peerservice` now say so.

## To check by hand

- `pattern/PATTERN-peer-join.md`, the WSL bound: confirm that the stale-status rule names every dial that goes on,
  including to SSH peers.
- `pattern/PATTERN-peer-join.md`, the WSL bound: confirm that the listen address is stated as the code binds it.
- `pattern/PATTERN-reed-panes.md` and `internal/reedengine/doc.go`:
  confirm that neither claims a complete list of the options a Go decision reads.
- `pattern/PATTERN-daemon-wakeups.md`, the backoff rule: confirm that the list of fixed-interval waits is complete.
  Not every wait in the tree was checked.
- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` was not run,
  though the change edits a comment in its file.
  Run it with
  `lym gate test --tier 1 ./cmd/lym -- -run '^(TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain)$'`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
