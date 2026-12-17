# dotnet restore and build fail inside a tent on the C# hub

`tenting-dotnet-nuget-denied` · Note · bug

Found in docs/research/area-trial-sandboxes-round-3.md. A tented drift capture on the C# hub failed with The build failed and no compiler error, and the run gate build of the same solution failed with 0 errors after 10 minutes. The hub orch read the cause as the shipped agent policy granting no ~/.nuget; that is not proven.