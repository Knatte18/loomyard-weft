# Give each tent its own /tmp and scratch home

`tent-private-mounts` · Note · enhancement, shuttle

Depends on: [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md)

## Seen

tenter confines by a Landlock path allowlist, so every tool that writes somewhere unexpected becomes its own case.
On the C# hub, MSBuild's worker nodes bind their named pipe at `/tmp/MSBuild<pid>` whatever `TMPDIR` says, and all of them died in the tent;
`~/.nuget`, `~/.dotnet` and `~/.local/share/NuGet` are further paths dotnet writes.
A container would make most such cases vanish, since it owns its `/tmp` and its home,
but it leaves the git broker, the network policy, the login handling and tmux as hard as they are now,
and adds an image to keep current on every machine, Septim's WSL included.

## Idea

Give each tent a private mount namespace inside tenter:
its own `/tmp` and its own scratch home for tool caches, bind-mounting only the folders its role needs.
Path cases like MSBuild's pipes and NuGet's caches then work without a grant each,
while tenter keeps the broker, the network proxy and the login handling it has.
Weigh it once the C# tent trial has landed and its proof build shows what a single `/tmp` grant fixes.
