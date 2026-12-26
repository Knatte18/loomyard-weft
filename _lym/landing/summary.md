# Settle where the PATTERN texts and the code disagree

`e779db993` shortened the background files under `pattern/` and listed the places where a text and the code disagreed without a plain right side.
Each is now decided from the code, its history and the rule's reason.
The peer-join background gets back the admission rules the shortening dropped.
No production behaviour changes: apart from texts and comments, only one guard test is stricter.

## Who a machine admits

`PATTERN-peer-join` was compared with the version before `e779db993` and with `lymnet/peerservice` and `lymnet/peerengine`.
The relay section had lost nothing.
These rules were lost elsewhere, still hold in the code, and are back:

- A tagged machine, one with no tailnet address and one with no `tailscale` run no discovery.
- A record holds at most 64 peers, and what a peer says of itself never writes this machine's role.
- Behind the port proxy of a Windows host, a peer is learned over the tailnet only by dialling it.
  An accepted connection serves a recorded key, tells a blocked key of its block and learns no one else.
  With a stale host status the machine dials no one and ends no link.
- Announcements use interfaces with a private address alone, and one of a recorded host key gives only an address.
- The forced command of an SSH link reaches the service through a socket only the operator's user reaches.

Two rules the code holds and neither version stated are added to the relay section:
the far end must prove the very name and key the relay introduced (`admitsProved`),
and an introduction that comes over a relayed link is refused (`readIntroductions`).

## Each mismatch

| Text | Right side | Why |
|---|---|---|
| `PATTERN-daemon-wakeups`, shuttle's `Wait` and `lym orch watch` | Code | `8bee7b83f`, which introduced the rule, kept both on fixed polls by decision. The text states them as exceptions with their bounds. |
| `PATTERN-daemon-wakeups`, the three exceptions the shortening added | Code | All three are exceptions: each spawns at a fixed interval. The load-turn hold is narrowed, since it does double its wait after an API error. |
| `PATTERN-config-layers`, direct reads of layer files | Code | A rewrite needs the one file's own bytes, not the stack. The lookup of `beam.autonomy_cells` reads tracked files alone and reports one it cannot read. The text admits these two cases only. |
| `PATTERN-fabric-boundary`, `configsync` and `weftname` | Code | `3d3b48127` took `configsync` out of the owner set, and it spells no side name now. The import list is narrower than the owner set, so the text names that list. Three test comments follow. |
| `PATTERN-child-processes`, `os.Executable` in `lymnet/farmserve` | Code | The network module may not import `selfexec`. The text states the exception and what the path is used for. |
| `PATTERN-cli-cobra`, packages with no engine | Code | `claudecli`, `gatecli` and `helpcli` have none and join the list. |
| `PATTERN-leaf-packages`, `buildinfo` | Text | The package doc and the test's own header say it imports nothing. The test let the standard library through by accident, and now refuses it. |
| `PATTERN-lym-files`, ignored lock files | Both | The code writes no such ignore, but an older hub's exclude file may still hold some. The text states that bound. |
| `PATTERN-test-only-code`, functions with no caller yet | Text | No entry of `testOnlyCodeAllowed` is of that kind, so the comment that admitted it is cut. |
| `PATTERN-reed-panes`, display-only options | Code | `internal/reedengine/doc.go` holds the full list and says the pattern states the rule. The rule now covers that list. |
| `PATTERN-test-isolation`, who imports `llmkit` | Text | Tests name their tier in a call, so the kit's "`llm`-tagged" was out of date. |
| `PATTERN-test-stand-ins`, the failed-batch landing test | Text | The fake seat engine came two days after the rule, and the exception its comment claimed was never stated. The comment is corrected. |
| `internal/gatecli/stepsdoc.go`, a guard's tier | Code | `impactset.FileTier` reads the opening `Require` call first and the build tag only without one. |
| `docs/benchmarks/running-tests.md`, a failing `git rev-parse` at `tier0` | Rule | `418276937` bars it by decision, since a refusal that stops working would start git unseen. |

## Design decisions

- The fake seat engine in `internal/loomcli/finalize_queue_bisect_test.go` still stands.
  Replacing it is a larger change to the landing tests, and is filed on its own as the note `bisect-test-fixer-fake`.
- `docs/benchmarks/test-suite-timing.md` still says a failing `git rev-parse` was permitted.
  It records past measurements, which are not rewritten.
- Every background file stays under the 10,240-byte cap; the longest one changed is `PATTERN-config-layers.md` at 9,890 bytes.
- `TestLeafInvariant_ImportsNothing` in `internal/buildinfo` replaces `TestLeafInvariant_AllowlistOnly`, which allowed more.

## To check by hand

- Read `pattern/PATTERN-peer-join.md` once more, since no test compares it with the code.
- The tests were not run on this change; four of the six changed Go packages were checked with `go vet`, not `internal/loomcli` or `cmd/lym`, where only comments changed.

## Merge danger

**Door:** two-way
**Blast radius:** docs
