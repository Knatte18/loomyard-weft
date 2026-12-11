# Mail from another machine is deduplicated by sender and id alone, losing a message on id reuse

`creel-machine-dedup-loses-mail` · Note · bug, creel

`internal/creelengine/machineinbound.go:72-76` treats any held message with the same sender and sending id as the one being delivered and answers accepted with its id, without comparing body, receiver or reply-to. The cross-hub path compares the whole message and refuses a clash (`receive.go:229-254`).

When the sending machine's creel ids restart, after its journal is reset, within the retention window, a new message carrying an old id is answered accepted, the relay settles it delivered, and its text is lost.

Fix in one line: compare the whole message and refuse a clash, as the cross-hub path does.