# Fixing code review round 1: account walk letters

F1's proposed fix rested on "a dirty board skips the hub-wide step", which holds only for a board behind its upstream.
The review named the skip path as unverified only for the fixture, and I confirmed the premise the same narrow way, without reading the pull rule.
The self-check forks caught it after the first commit, which cost a second design, a second round of red-checks and a change to the carry tests' fixture.
