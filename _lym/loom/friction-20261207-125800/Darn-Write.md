# Running the two area walks through one long `lym gate test` call

An edit to a tracked file while the call ran made the next poll a new call.
The first spawn fixed the table builder's parser while walk 2 was in its farm step, then ran the same `lym gate test` command again to poll.
The gate took the changed tree for a new request, abandoned the running call and started the package over.
That cut walk 2 short and began a third walk, which the decision record forbade, and it had to be stopped by hand.
Nothing in the `done: false` answer says that an edit turns the next poll into a new run.

The same spawn then ran into its three-hour limit before the report was written.
Each walk takes about 25 minutes under strace and the call can only be polled in the foreground,
so most of that spawn's time went to waiting on it.
