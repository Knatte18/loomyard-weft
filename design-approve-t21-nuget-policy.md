# Approve the NuGet read grants of the C# tent trial

`approve-t21-nuget-policy` · Note · user · done

Approve the changed trial policy copy of tenting-dotnet-nuget-denied,
which adds read grants for `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages`.

Run from a host shell outside any lym session:

```
TENTER_CONFIG_DIR=/home/knatte/Code/loomyard-LYMHUB/tenting-dotnet-nuget-denied/cs-trial/policy lym tenter approve
```

The run then makes its last allowed proof build.
