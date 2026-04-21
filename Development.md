# Development & Release Guide

## Building the Solution

```powershell
dotnet build
dotnet run --project BillSplittingUI
```


## Creating a Release

```
dotnet publish BillSplittingUI -c Release -r win-x64 --self-contained false -o ./publish/win-x64
dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained false -o ./publish/linux-x64
dotnet publish BillSplittingUI -c Release -r osx-x64 --self-contained false -o ./publish/osx-x64
dotnet publish BillSplittingUI -c Release -r osx-arm64 --self-contained false -o ./publish/osx-arm64
```

2. **On GitHub**:
   - Go to Releases → Draft a new release
   - Create a tag (e.g., `v1.0.0`)
   - Upload the contents of the `publish` folder
   - Peers can download and run the `.exe` directly without needing .NET

## Git Workflow

Before committing, ensure `.gitignore` excludes:
- `bin/`
- `obj/`
- `publish/`
- `.vs/`
- `*.user`

Commit only source code files (`.sln`, `.csproj`, `.cs`, etc.)
