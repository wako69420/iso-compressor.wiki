# 📖 Information and Instructions

Welcome to the **ISO Compressor** wiki! This tool was built to make compressing PS1, PS2, and PSP backups as effortless as possible.

## 🖥️ Mac GUI App Instructions

The easiest way to use this tool on macOS is with the drag-and-drop GUI.

1. **Download:** Go to the [Latest Releases](https://github.com/wako69420/iso-compressor/releases) page and download `ISO_Compressor_Mac.zip`.
2. **Extract:** Unzip the file to get the `ISO Compressor (Mac).app`. (You can place this in your Applications folder or Desktop).
3. **Usage:**
   - You can simply **double-click** the app to open it and select a file.
   - OR, you can **drag-and-drop** your `.iso`, `.cso`, or `.cue` file directly onto the app icon!
4. **Select Format:** A window will pop up asking which format you want to compress into (CHD, CSO, ZSO). Pick the correct one for your emulator or hardware.
5. **Auto-Updates:** When you launch the app, it will silently check for updates. If a new version is out, it will ask if you want to download it automatically.

> **Note on PS1 Games:** If your PS1 game has multiple `.bin` files and one `.cue` file, make sure they are all in the same folder. **Only drag and drop the `.cue` file** onto the app!

---

## ⌨️ Terminal TUI Instructions (Mac, Linux, Windows)

If you prefer using the command line, or if you are on Windows or Linux, we have a fully interactive Terminal User Interface (TUI).

### Installation Commands

**macOS:**
```bash
curl -sL https://raw.githubusercontent.com/wako69420/iso-compressor/master/CLI/install_mac.sh | bash
```

**Linux:**
```bash
curl -sL https://raw.githubusercontent.com/wako69420/iso-compressor/master/CLI/install_linux.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/wako69420/iso-compressor/master/CLI/install_win.ps1 | iex
```

### Usage
Once installed, simply type the following command into your terminal:
```bash
iso-compressor
```
This will launch the interactive menu where you can drag and drop files directly into your terminal window!
