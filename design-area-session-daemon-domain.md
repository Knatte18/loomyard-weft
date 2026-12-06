# A hub daemon a narrowed area session starts runs in that session's narrow domain

`area-session-daemon-domain` · Task · enhancement, creel, farm, process · running · Code-Burler-Review

## Seen (area-session-folders, 2026-12-05)

Inside an area, a task session narrows below the hub's Landlock domain to its pair (`lym area session`).
Every process it starts inherits that domain.
A hub-level daemon a lym verb of that session starts on demand would then serve the whole hub from one pair's folders:
the creel daemon, if a session's `lym creel post` finds none running, the farm listener, if a session's gate call starts it, and a background pusher of another target.
The creel daemon could then reach neither other pairs nor the hub's tmux socket, so delivery to every pane would fail until the hub restarts.
`lym loom peers` from a narrowed session also reads no other pair, and reports each as unreadable.

## Idea

Start such daemons through the supervisor's launcher, as the boot verb starts the tmux server, so each runs in the hub's domain whoever asks for it; or have a narrowed session refuse to start one and name the way forward.