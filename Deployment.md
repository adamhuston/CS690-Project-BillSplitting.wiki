# Deployment

## For Users: Download and Run

### Download

Go to the Releases page on Github and download the latest release for your platform.

Latest version is here: [Latest Version](https://github.com/adamhuston/CS690-Project-BillSplitting/releases)

**Choose the correct file for your operating system:**
- **Windows (64-bit)**: `BillSplitting-win-x64-vx.y.z.zip`
- **Linux (64-bit)**: `BillSplitting-linux-x64-vx.y.z.zip`
- **macOS (Intel)**: `BillSplitting-osx-x64-vx.y.z.zip`
- **macOS (Apple Silicon)**: `BillSplitting-osx-arm64-vx.y.z.zip`

### Requirements

**No .NET installation required!** These are self-contained releases that include everything needed to run.

### Installation and Running

#### Windows

1. Extract the downloaded ZIP file to a folder on your computer
2. Open PowerShell or Command Prompt in that folder
3. Run:
   ```powershell
   .\BillSplittingUI.exe
   ```

#### Linux

1. Extract the downloaded ZIP file to a folder on your computer:
   ```bash
   unzip BillSplitting-linux-x64-vx.y.z.zip -d BillSplitting
   cd BillSplitting
   ```

2. **Important:** Make the application executable:
   ```bash
   chmod +x BillSplittingUI
   ```

3. Run the application:
   ```bash
   ./BillSplittingUI
   ```

**Linux Notes:**
- The CSV data files (`bills.csv`, `debts.csv`, `payments.csv`, `people.csv`) will be created in the same directory as the executable
- Ensure you have write permissions in the installation directory
- If you get "Permission denied", verify you ran `chmod +x BillSplittingUI`

#### macOS

1. Extract the downloaded ZIP file to a folder on your computer
2. Open Terminal in that folder
3. Make the application executable:
   ```bash
   chmod +x BillSplittingUI
   ```

4. Run the application:
   ```bash
   ./BillSplittingUI
   ```

**macOS Notes:**
- On first run, macOS may block the app. Go to System Preferences → Security & Privacy → General and click "Open Anyway"
- Alternatively, you can remove the quarantine flag: `xattr -d com.apple.quarantine BillSplittingUI`

---

