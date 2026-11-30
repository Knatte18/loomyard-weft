# Burler fix, code round 1: F3's proposal removed a reachable behaviour

F3 read the Plan-Write settle as keyed on the park mark, and its proposed row built a state to match.
The producer never writes a record holding both a mark and a merged tip, so the proposal made the settle unreachable.
I applied it as proposed and only the fix-proposal self-check fork caught it.
The review prompt could ask for the writer of a state to be read before a finding narrows when a hook acts on it.
