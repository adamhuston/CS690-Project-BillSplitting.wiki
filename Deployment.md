# Deployment

## Download

Go to the Releases page on Github and download the latest release.

v1.0.0 is here: [v1.0.0 Release](https://github.com/adamhuston/CS690-Project-BillSplitting/releases/tag/v1.0.0)

To test run the application, be sure to use **BillSplittingv1_0_0.zip**, not the source files.

Extract the contents of the downloaded ZIP file to a folder on your computer.

## Requirements

- .NET 9.0 Runtime (or SDK) or greater installed on your machine
- Windows, macOS, or Linux

## Running the Application

1. Unzip the release (_BillSplittingv1_0_0.zip_)
2. Open a terminal in that folder
3. Run: 

### On macOS/Linux:

```bash
cd publish
dotnet BillSplittingUI.dll
```

### On Windows:

```powershell
cd publish
.\BillSplittingUI.exe
```

### Dev Mode
For acceptance test output, pass the `--dev` flag:

*On macOS/Linux:*

```bash
dotnet BillSplittingUI.dll -- --dev
```

*On Windows:*
```powershell
.\BillSplittingUI.exe --dev
```

## Notes

- Data is stored in memory only - it resets each time you run the application.
- Currency is hardcoded as USD for now
- Person IDs are not validated against a person list yet