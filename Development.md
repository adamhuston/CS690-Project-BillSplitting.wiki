# Development & Release Guide

## Building the Solution

```powershell
dotnet build
dotnet run --project BillSplittingUI
```


## Creating a Release

Quick reference:
```
dotnet publish BillSplittingUI -c Release -r win-x64 --self-contained false -o ./publish/win-x64
dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained false -o ./publish/linux-x64
dotnet publish BillSplittingUI -c Release -r osx-x64 --self-contained false -o ./publish/osx-x64
dotnet publish BillSplittingUI -c Release -r osx-arm64 --self-contained false -o ./publish/osx-arm64
```

## Building Releases

### Publishing for All Platforms

To create release builds for distribution, run these commands from the solution root:

```bash
# Windows (64-bit)
dotnet publish BillSplittingUI -c Release -r win-x64 --self-contained true -o ./publish/win-x64

# Linux (64-bit)
dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained true -o ./publish/linux-x64

# macOS (Intel)
dotnet publish BillSplittingUI -c Release -r osx-x64 --self-contained true -o ./publish/osx-x64

# macOS (Apple Silicon)
dotnet publish BillSplittingUI -c Release -r osx-arm64 --self-contained true -o ./publish/osx-arm64
```

### Creating Release Packages

After publishing, create ZIP files for each platform:

```powershell
# Windows (PowerShell)
Compress-Archive -Path .\publish\win-x64\* -DestinationPath BillSplitting-win-x64-v1.0.0.zip
Compress-Archive -Path .\publish\linux-x64\* -DestinationPath BillSplitting-linux-x64-v1.0.0.zip
Compress-Archive -Path .\publish\osx-x64\* -DestinationPath BillSplitting-osx-x64-v1.0.0.zip
Compress-Archive -Path .\publish\osx-arm64\* -DestinationPath BillSplitting-osx-arm64-v1.0.0.zip
```

```bash
# Linux/macOS
cd publish
zip -r ../BillSplitting-win-x64-v1.0.0.zip win-x64/
zip -r ../BillSplitting-linux-x64-v1.0.0.zip linux-x64/
zip -r ../BillSplitting-osx-x64-v1.0.0.zip osx-x64/
zip -r ../BillSplitting-osx-arm64-v1.0.0.zip osx-arm64/
cd ..
```

### Build Options

**Self-Contained (Recommended for users):**
- Includes .NET runtime
- Larger download size (~60-70 MB per platform)
- No installation requirements for users
- Use `--self-contained true`

**Framework-Dependent (Smaller downloads):**
- Requires .NET 9.0 Runtime installed on user's machine
- Smaller download size (~200 KB)
- Use `--self-contained false`

### Additional Publishing Options

**Single File Executable:**
```bash
dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/linux-x64-single
```

**Trimmed (Smaller size, advanced):**
```bash
dotnet publish BillSplittingUI -c Release -r linux-x64 --self-contained true -p:PublishTrimmed=true -o ./publish/linux-x64-trimmed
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
