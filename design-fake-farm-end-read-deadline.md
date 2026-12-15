# Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout

`fake-farm-end-read-deadline` · Task · bug, farm, testkit, gate · draft

Depends on: [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)

Imported from [issue #470](https://github.com/Knatte18/loomyard/issues/470).

A hung test row ran to the test binary's 20 minute timeout, twice, before the card fixer saw any failure.

What happened: a weaver wrote a test for the farm listener's release push using a fake farm end.
One new row waited on the fake end's `conn.Receive()` for a frame the listener never sent.
The agent's note:

> The read has no deadline, so the row hung until the test binary's 20 minute timeout, in tier0 and again in tier1,
> and the card gate took most of an hour before its fixer saw the failure.
> A deadline on the fake farm end's reads would fail such a row at once.

Why it is abnormal: a setup mistake in one row cost most of an hour of gate time because the fake farm end's reads block forever and the gate's only bound is the binary timeout.
Every later test that uses the fake end can hit the same wait.

What to do: give the fake farm end's `Receive` (and any similar test connection helper) a short default deadline that fails the row with a clear message.
Consider whether `lym gate test` should kill a test binary earlier than 20 minutes when it prints no output.

Provenance: farm-release-swap/weaver-02-listener-reports-and-pushes-a1.md
