# Testing the listener's release push from a fake farm end

One new test row waited on `conn.Receive()` for a frame the listener never sent, a mistake in the row's setup.
The read has no deadline, so the row hung until the test binary's 20 minute timeout, in tier0 and again in tier1,
and the card gate took most of an hour before its fixer saw the failure.
A deadline on the fake farm end's reads would fail such a row at once.
