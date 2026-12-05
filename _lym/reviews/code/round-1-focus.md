---
round: 1
focus:
  - "Report tables against `docs/research/platform/area-access-probes/data/*-run{1,2,3}.txt`: does each cell of the question 1, 2, 3 and 5 tables, and each figure in 'Answer in brief' (the 44 to 110 µs range, the −62 to +29 ms range, the 1 and 4 `sum.golang.org` counts), match the raw output of all three runs?"
  - "Question 3 asks for the time added per connection as the median of 20 connections per program: does the loopback echo measurement (section 4 of `proxyprobe`) plus the 20-run wall-time medians per program satisfy that, and does the report state what each figure does and does not resolve without overclaiming?"
  - "Question 1: does `netprobe` and its `confine` ruleset really exercise `LANDLOCK_ACCESS_NET_CONNECT_TCP` with one allowed port on loopback and remote, and is the MPTCP finding backed by a socket made with `IPPROTO_MPTCP` and not an artifact of the probe (fallback to plain TCP, wrong protocol constant, handled rights)?"
  - "Question 2: does the `-no-udp` filter in `confine/main.go` refuse `socket` for exactly `SOCK_DGRAM` and `SOCK_RAW` on `AF_INET` and `AF_INET6` (type masking of `SOCK_NONBLOCK`/`SOCK_CLOEXEC`, the arch check, the default action), and do the report's claims about ping, Go's resolver, `dig +tcp` and the proxy-env runs follow from what ran?"
  - "Question 5: does `folders.sh` produce the seven cases the table lists, with the nesting each row names, and do the claims in the prose that follow (no widening by a later domain, the parent keeps access, children inherit) follow from those rows and the cited earlier reports?"
  - "Question 4 asks for an answer from Claude Code's documentation alone, marked as read not tested: check each answer's wording against the quoted docs, and whether the hooks field tables read 'through a summary' is a claim the report may make while still answering the question."
  - "The Cap and 'Who runs what' sections of the answer key: three runs per probe, one machine, probes under `.scratch/`, never inside a hub's area or against a running hub, no Claude session launched. Does `run.sh` and the committed layout keep to these, and do the committed data files carry no machine-specific or private paths beyond the `<work>` placeholder?"
  - "Repository rules for a research report: header block fields, `docs/research/README.md` index entry format and Outcome wording, and the `by:` line of the report header. Does the report or the README entry name the writing tooling (a darn writer, the Sketch, the board) in a way the repository's constraints document forbids, and does the `status`/`outcome` header agree with the README entry?"
  - "The claim in `_lym/landing/summary.md` against the diff, including its `## Merge danger` section: the door and blast radius lines must hold one word each and match a diff that adds only docs, probes and data."
  - "Commit messages: the second commit states that Multipath TCP connects pass the port rule on this kernel, and the report says 'Go 1.24 and later listen with Multipath TCP by default'. Is each such claim backed by a run or a cited source in the diff, with figures from the current code?"
---

Docs-only diff: three standalone Go probes, two shell scripts, raw data of three runs, one report and one README line.
The answer key is the decision record's board entry alone, with five questions, a who-runs-what rule and a cap.
