# Bound the key files an unknown caller can leave

A machine makes a key file for each name a caller gives it.
Behind a Windows port proxy it cannot tell who calls, and a caller that proved a key left its file for good:
the proof removed the mark that the cap on such files counts.
So any process that reached the port could leave one key file per name, without limit.

Now a key proved by a caller that is not learned keeps its mark, and the mark notes the proof.
A machine keeps at most 256 marked keys that a connection proved and 256 that none did.
Past either bound the oldest key of that kind is removed.
A key loses its mark once the peer record takes its machine in, or when a block names that machine,
so a known peer's key file is never dropped.

## Design decisions

- **Two bounds, not one.**
  A machine that dials another may record the key it was answered with before the other side has learned it.
  Callers that only say hello, or only ask who a machine is, therefore still cannot push out a proved key.
- **Keys are kept, not withheld.**
  Keeping no file for an unlearned caller would give it a new key at each connection.
  Two machines behind port proxies learn each other only by dialling,
  so the one that dialled first would then refuse the other's new key as a name held by another key.
- **The mark is settled under the peer record's lock**, together with the verdict on the caller.

## What the greeting tells an unknown caller

It cannot be cut without breaking a join, so it stays as it was.
The answering hello holds the machine's name, its key for the name the caller gave, and the release key it trusts.

- The dialling side picks its own key by the answered key and name, and the name is part of what both sides sign.
- A joining machine asks the others who they are before any key is known, and pins the release key they answer with.
  Behind the port proxy such a machine looks like any other caller.
- The release key could be left out for a caller that is not asking, but that hides nothing: any caller can ask.

## What is left

- Many callers that each prove a key can push out the key made for a machine that is not learned yet.
  If that machine had already recorded the key, it refuses this one until its operator forgets this machine there.
  `docs/security.md` and `pattern/PATTERN-peer-join.md` say so.
- Key files that such callers left before this change have no mark, so they stay and are not counted.

## Tests

No new top-level test.
`TestLearningAPeerFollowsItsProvenKey` checks both bounds and that a known peer's key stays.
`TestJoinedMachinesLinkAndNoOtherDoes` has 257 unknown callers prove a key to a machine behind a port proxy,
and then has a known peer link again.
Neither was run by hand while writing the change; the packages pass `go vet`.

## Merge danger

A revert does not bring back a key file that a bound removed.

**Door:** one-way
**Blast radius:** peering
