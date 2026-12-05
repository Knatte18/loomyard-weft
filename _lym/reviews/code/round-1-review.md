---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:18
    summary: The change description says the raw output of all twelve runs is committed, but data/ holds nine files, three runs each of netprobe, proxyprobe and folders.
    fix: "In _lym/landing/summary.md line 18, replace \"all twelve runs\" with \"all nine runs, three of each of netprobe, proxyprobe and folders.sh,\" so the sentence reads: The raw output of all nine runs, three of each of netprobe, proxyprobe and folders.sh, is committed under `data/`, with the work folder's path written as `<work>`."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/README.md:322
    summary: The index entry's outcome adds a clause on Multipath TCP that the report's preamble outcome lacks, while the index's own rules say the entry's outcome may be shorter than the preamble's, never longer.
    fix: "Make the report's preamble outcome carry the index entry's text: in docs/research/platform/area-access-probes-2026-12.md line 9, change the outcome line to `  open; nothing has yet acted on the study, and Multipath TCP passing the port rule is unaddressed.` and leave docs/research/README.md line 322 as it is."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/platform/area-access-probes-2026-12.md:98
    summary: The report states that Go 1.24 and later listen with Multipath TCP by default and that curl and git connect over plain TCP, but no probe ran this and the report cites no source for it.
    fix: "In docs/research/platform/area-access-probes-2026-12.md line 98, link the Go claim to its source, the Go 1.24 release notes' net section (https://go.dev/doc/go1.24#net), and mark the curl and git part as read rather than run, for example: Go 1.24 and later listen with Multipath TCP by default ([Go 1.24 release notes](https://go.dev/doc/go1.24#net)), and a Go dialer uses it when set to; curl and git connect over plain TCP unless told otherwise, which no probe here checked. Unverified: the reviewer did not fetch the release notes page; the fixer confirms the net section says ListenConfig uses MPTCP by default before linking it, and drops the sentence if it does not."
  - id: F4
    severity: NIT
    class: consistency
    location: docs/research/platform/area-access-probes-2026-12.md:135
    summary: The table gives the port-ruled dig +tcp outcome as a refused connection, which reads as ECONNREFUSED, while all three runs show Landlock's permission denied.
    fix: "In docs/research/platform/area-access-probes-2026-12.md line 135, replace the last cell `exit 9, connection to `127.0.0.53#53` refused` with `exit 9: connection to `127.0.0.53#53` failed: permission denied`."
---

### [LOW] The change description miscounts the committed runs

**Location:** `_lym/landing/summary.md:18`
**Issue:** The summary says "The raw output of all twelve runs is committed under `data/`".
`run.sh` runs netprobe, proxyprobe and folders three times each, and `docs/research/platform/area-access-probes/data/` holds nine files, `<probe>-run{1,2,3}.txt` for those three probes.
`confine` is never run on its own, so it adds no data file.

### [LOW] Index outcome is longer than the report's preamble outcome

**Location:** `docs/research/README.md:322`
**Issue:** The preamble's outcome reads "open; nothing has yet acted on the study."
The index entry reads "open; nothing has yet acted on the study, and Multipath TCP passing the port rule is unaddressed."
The index's preamble section says each entry "ends with the study's outcome, which may be shorter than the preamble's", so the preamble is the full record and the entry is the shortened one.
Here the entry carries a clause the preamble lacks.
The preamble test only checks that the entry's outcome opens with the status, so it passes, but the two records disagree.

### [LOW] Uncited claim about Go's and curl's Multipath TCP defaults

**Location:** `docs/research/platform/area-access-probes-2026-12.md:98`
**Issue:** The focus asks whether each Multipath TCP claim is backed by a run or a cited source.
The finding that an `IPPROTO_MPTCP` socket passes the port rule is backed by all three netprobe runs, and the commit message's claim rests on the same runs.
The sentence "Go 1.24 and later listen with Multipath TCP by default, and a Go dialer uses it when set to; curl and git connect over plain TCP" has no run and no citation behind it.
It is consistent with what I know of Go 1.24's net changes, but a reader of a research report cannot tell it apart from the measured findings around it.

### [NIT] Port-ruled dig +tcp outcome worded as a refused connection

**Location:** `docs/research/platform/area-access-probes-2026-12.md:135`
**Issue:** All three proxyprobe runs print `;; Connection to 127.0.0.53#53(127.0.0.53) for github.com failed: permission denied.`, which is Landlock's `EACCES`.
The table's "connection ... refused" reads as `ECONNREFUSED` from the resolver, which is a different cause.

## Verdicts on the focus entries

- **Tables against the data.**
  Every cell of the question 1, 2, 3 and 5 tables matches all three runs.
  The section 3 medians and differences match the raw `median:` lines exactly (+6.4, −4.3, −21.6, −24.3, +9.0, −40.2, −61.7, +29.1, +3.4).
  The loopback rows match the raw lines (80/190/110, 51/141/89, 26/70/44); run 2's 89 comes from the probe's own microsecond rounding, not an error.
  The 44 to 110 µs range, the −62 to +29 ms range, `proxy.golang.org` once and `sum.golang.org` four times, and the 19 to 52 ms upstream dial medians all hold.
- **Question 3's per-connection time.**
  Not a defect.
  The loopback echo measurement isolates the proxy's own cost per connection, and the report says plainly that the 20-run medians of the real programs cannot resolve it.
  It does not claim more than either figure shows.
- **Question 1 and Multipath TCP.**
  `netprobe` creates the socket with `unix.Socket(AF_INET, SOCK_STREAM|SOCK_CLOEXEC, IPPROTO_MPTCP)` and connects it directly, so `net.Dialer` cannot fall back to TCP.
  If the kernel had refused MPTCP, the socket call would have failed and been reported.
  `confine` handles only `LANDLOCK_ACCESS_NET_CONNECT_TCP` and adds a `LANDLOCK_RULE_NET_PORT` rule for the one port.
  The plain TCP rows show the rule working, so the MPTCP rows are not caused by an unapplied ruleset.
- **Question 2's filter.**
  I traced the BPF jumps instruction by instruction.
  It checks the architecture first, refuses the x32 bit, sends every call but `socket` to allow, and matches the domain against `AF_INET` and `AF_INET6` at offset 16.
  It masks the type at offset 24 with `0xf`, which drops `SOCK_NONBLOCK` and `SOCK_CLOEXEC`, then refuses `SOCK_DGRAM` and `SOCK_RAW` with `EPERM` and allows everything else.
  The ping, Go resolver, `dig +tcp` and proxy-environment claims follow from section 1 and section 2 of the runs.
  The claim that the area's current filter allows `io_uring_setup` matches `internal/areaengine/restrict_filter_linux.go`.
- **Question 5.**
  `folders.sh` produces the seven cases with the nesting each row names, and the table matches all three runs.
  The cited facts in earlier reports check out: the widening write in `landlock-area-2026-11-23.md`, and the grandchild widen, 16/17 `E2BIG` and nested-signal `EPERM` results in `landlock-trials-2026-12.md`.
  So does the per-session inner layer that `sandboxing-options-2026-10-30.md` proposes.
- **Question 4.**
  I fetched the four cited pages.
  The quoted WebSearch, proxy and SOCKS sentences, the `skipWebFetchPreflight` sentence and the security page's separate-model-call sentence are supported.
  None of the pages says where WebFetch fetches, which matches the report.
  The hook field tables could not be read verbatim here either, so it is right for the report to say it read them through a summary, and the answer still stands as read in the docs.
- **Cap and who runs what.**
  `run.sh` runs each probe three times, each in a fresh directory under the given work folder, and starts no Claude session.
  The data files hold no home path, user name or temp path; only `<work>` appears.
- **Report header, index entry and tooling names.**
  The `by:` line follows the index's own defined format and example.
  This repository is the tooling's own, so naming lym in the report is the repository's subject, not a leak.
  The status matches the index; the outcome mismatch is F2.
- **Merge danger.**
  `two-way` and `docs` fit a diff that adds only a report, an index line, build-ignored probe sources, scripts and data.
- **Commit messages.**
  The Multipath TCP claim of the second commit is backed by the runs; the Go 1.24 claim in the report is F3.

The three probes pass `go vet` from the repository root, and `gofmt -l` reports nothing.
