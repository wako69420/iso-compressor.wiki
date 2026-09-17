# Troubleshooting & FAQ

### Can I compress PS3 games to use in RPCS3?
**No, do not compress PS3 games to CHD or CSO!**
Unlike PCSX2 (which adopted CHD) or Dolphin (which adopted RVZ), the RPCS3 development team has not officially adopted any compressed disc format. RPCS3 strictly **does not support** the CHD format. If you compress your PS3 ISOs into CHD, the emulator will completely fail to read them.

**How to save space on PS3 games:**
1.  **Scrubbing:** Ripped PS3 games often contain gigabytes of useless dummy data and old firmware updates (the `PS3_UPDATE` folder). You can use community tools like *PS3 ISO Tools* to safely "scrub" (delete) this junk data from the ISO while keeping it 100% playable.
2.  **OS Compression:** You can use "transparent OS compression" (like *CompactGUI* on Windows 10/11 or APFS compression on Mac). This forces your computer's hard drive to shrink the folder, but tricks RPCS3 into thinking it is totally uncompressed.

### Why do PS Vita games not use CSO or CHD?
Native PS Vita games (like *Persona 4 Golden*) **do not have a playable compressed format**. 
Unlike the PSP, the Vita does not use `.iso` files for its own games. Instead, native Vita games are simply installed as a standard, uncompressed folder structure on your memory card (usually via the NoNpDrm plugin). 

*(Note: If you are using Adrenaline on your Vita to play PSP or PS1 games, Adrenaline acts exactly like a real PSP. You absolutely CAN use CSO, ZSO, and CHD files inside Adrenaline!)*

### Why did the Auto-Updater fail silently on Mac/Linux?
If you used a very early version of the TUI, Option `[6] Auto-Update CLI Tool` may have printed "Success!" without actually updating the tool. 
Because the auto-updater relies on `sudo` (your Mac/Linux admin password) to move the newly downloaded file into your system's global `/usr/local/bin` folder, running the installation script instantly through a piped stream (`curl | bash`) caused the OS to block the password prompt from showing up. 

**The Fix:** This has been permanently patched in v1.4.0+. To fix a broken installation, simply run the master installation command directly in your terminal one last time:
```bash
curl -sL https://raw.githubusercontent.com/wako69420/iso-compressor/master/CLI/install_mac.sh | bash
```
