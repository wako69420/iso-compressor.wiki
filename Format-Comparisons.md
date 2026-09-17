# Format Comparisons (CHD vs CSO vs ZSO)

When dealing with massive game backups, choosing the right compression format is critical. This tool explicitly outputs three distinct formats, each tailored for a specific use case.

## 1. CHD (Compressed Hunks of Data)
**Best for:** Emulators on PC/Mac/Mobile (DuckStation, PCSX2, RetroArch)
**Format Supported By:** Emulators only. Real hardware cannot read CHD natively.

CHD is the absolute gold standard for CD and DVD-based game preservation. It uses extremely advanced, multi-layered lossless compression:
*   **LZMA / zlib:** Used to aggressively shrink standard game code and data.
*   **FLAC:** Used to perfectly compress raw CD-Audio tracks (which is why it is flawless for PS1 games).

Because CHD is so complex, a real PS1 or PS2 processor is not powerful enough to decompress it on the fly. However, modern PCs and phones can decompress it instantly, making it the perfect format for emulation.

## 2. CSO (Compressed ISO)
**Best for:** PSP Emulation (PPSSPP) and Legacy PSP Hardware (PRO/ME CFW)

CSO is the classic compressed format that has been around for over a decade. It utilizes standard **Zlib compression**. 
*   **The Pros:** It has near-universal compatibility with all legacy PSP Custom Firmwares and shrinks files incredibly well.
*   **The Cons:** Zlib compression is very tight, meaning it requires significant CPU power to unzip. On modern PCs (using PPSSPP), this is unnoticeable. But on a physical PSP, the weak CPU chokes while trying to decompress heavy games (like *God of War* or *GTA*), leading to severe lag spikes and audio stuttering.

## 3. ZSO (Z-Compressed ISO)
**Best for:** Real Physical Hardware (PSP via ARK-5 / PS2 via OPL)

ZSO is the modern replacement for CSO when playing on real hardware. Instead of Zlib, it uses the **LZ4 compression algorithm**.
*   **Why it's better for hardware:** LZ4 does not compress the file quite as small as Zlib, but it decompresses **up to 500% faster**. 
*   This means the ancient processors inside the PS2 and PSP can effortlessly unpack the game code in real-time, completely curing the lag spikes and stuttering associated with CSO files, while still saving you massive amounts of space!
