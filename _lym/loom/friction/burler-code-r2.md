# Fixing code review round 2: the prescribed measurement does not exercise the change

The decision record names `lym beam status -vv` as the call that measures one run listing.
With the prime's dobby live it reads the dobby's saved listing record and builds no run listing of its own,
so six calls started no git process and the earlier CPU table measured nothing about the change.
Neither the decision, the first measurement nor two reviews caught it; only counting `execve` calls showed it.
