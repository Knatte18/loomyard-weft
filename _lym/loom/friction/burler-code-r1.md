# Fixing code review round 1 of the sandbox verb broker

The tier2 sandbox smoke flow had never passed as reviewed: the board upsert lacked a type label, and its pusher outlived the package.
Both surfaced only when F3 asked for one run of the subtest.
The round's gate calls run tier0 and guards, so neither the implementing step nor the review showed it.
