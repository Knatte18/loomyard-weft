# Card 6 — forward-policy-recheck

**Create:**
- `plan:lymnet/farmserve#forwardRecheck` -> `const forwardRecheck = time.Minute`
- `plan:lymnet/farmserve#holdForward` -> `func holdForward(opts Options, peer string, held []int, in io.Reader) error`

**Edit:**
- `lymnet/farmserve#RunEntry`
- `lymnet/farmserve#TestFarmEntryServesItsCommandWordsAlone`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`
- `lymnet/farmserve/doc.go`

**Uses:**
- `lymnet/farmserve#entryFlags`
- `lymnet/testkit/farmkit#WritePolicy`

**Intent:** D8: the entry's `forward` word, which reads the policy once today, rechecks it each minute and ends when the peer's ports there changed, so a revoked peer's forward session ends within a minute.

`RunEntry`'s `forward` prints the ready line as today and hands over to `holdForward`, given the peer's ports in the policy it read.
`holdForward` holds while `in` stays open, as today, and every recheck period rereads `opts.PolicyFile`:
when the policy no longer approves the peer, or the peer's set of ports differs from `held`, it returns an error naming the change and that the sender's listener asks for its port again; stdin's end returns nil, as today.
A policy that cannot be read is no change: the forward holds and the next recheck reads again.
The period is `cmp.Or(opts.PolicyRecheck, forwardRecheck)`, floored at one second; `opts.PolicyRecheck` is set only by `-test-policy-recheck` beside `-test-root`, so production rechecks each minute.
The wait spawns nothing; `entry.go` joins `unboundedWaitFiles`, and the daemon-wakeups background lists the loop.
The ports stay parked all the same, since sshd keeps a forward it granted; the sender's `keepForward` loop asks the port again and is refused.

Test, tier1: `TestFarmEntryServesItsCommandWordsAlone` gains the subtest that runs `forward` with `entryFlags` and `-test-policy-recheck 1s`, reads the ready line, rewrites the policy file through `farmkit.WritePolicy` with the kit's peer removed, and wants the process to end within the session deadline with exit 1 and a line naming the change, stdin still open.
The existing forward subtest, which holds while stdin is open and ends at its close, stays as it is.

`farmserve`'s `doc.go` says the forward's recheck.

**ImpactSummary:** One branch of RunEntry gains a periodic policy reread; the sender side is unchanged, and the wake guard's list gains one file.
