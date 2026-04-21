# Development & Release Guide

## Building the Solution

```powershell
dotnet build
dotnet run --project BillSplittingUI
```


## Creating a Release

1. **Publish the application**:
**Windows (64-bit)**
`dotnet publish BillSplittingUI -c Release -r win-x64 --self-contained true -o ./publish/win-x64`

**Linux (64-bit)**
`dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained true -o ./publish/linux-x64`

**macOS (Intel)**
`dotnet publish BillSplittingUI -c Release -r osx-x64 --self-contained true -o ./publish/osx-x64`

**macOS (Apple Silicon)**
`dotnet publish BillSplittingUI -c Release -r osx-arm64 --self-contained true -o ./publish/osx-arm64`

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
