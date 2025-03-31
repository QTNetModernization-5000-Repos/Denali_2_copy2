## Denali

A simple .NET Framework library

## Notes

MSBuild.exe is installed here:
```
C:\"Program Files (x86)"\"Microsoft Visual Studio"\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe
```

build for release:
```
C:\"Program Files (x86)"\"Microsoft Visual Studio"\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe Denali\Denali.csproj /p:Configuration=Release
```

create nuget
```
C:\Users\Administrator\Desktop\nuget.exe pack Denali\Denali.nuspec
```

push nuget
```
dotnet nuget push --source "CrossRepo1" --api-key az .\AWS.Horizon.Denali.1.0.0.nupkg
```

Git Remotes:
- `github`: connected to GitHub here: https://github.com/CrossRepo1/Denali
- `gitlab`: TODO
- `bitbucket`: TODO
- `ado`: TODO

eg. `git push github main` to push main branch to github
