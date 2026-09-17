# The Magic of PS1 BIN & CUE Files

If you are new to PS1 emulation, you might be wondering why your PS1 games download as a messy folder full of multiple `.bin` files and one tiny `.cue` file, instead of a single `.iso` file like PS2 or PSP games.

Here is the breakdown of how PS1 formats actually work, and why CHD is the ultimate solution.

## Why `.ISO` is terrible for PS1
The `.iso` format is physically incapable of holding multiple tracks. It can only hold standard computer data. 
PS1 games, however, are essentially just interactive music CDs. A PS1 disc usually has one "Data Track" (the actual game code) followed by multiple "CD-Audio Tracks" (the background music). 

If you rip a PS1 game to `.iso`, all of the CD-Audio music tracks get permanently deleted because the format can't store them. If you play that `.iso`, you will play the game in dead silence (no background music). Because of this, nobody uses `.iso` for PS1 games.

## What is a `.CUE` file?
The undisputed standard format for PS1 games is `.bin` and `.cue`.
*   **`.bin` files:** These contain the actual raw data (the game code and the raw music audio).
*   **`.cue` file (Cue Sheet):** This is a tiny plain-text map. It tells the emulator exactly where the game data ends and where the music tracks begin so the soundtrack plays correctly.

## How our tool merges them into a CHD
Having 15 `.bin` files for a single game is a cluttered mess. Our tool fixes this using the `chdman` engine. 

When you want to compress a PS1 game, you simply **drag and drop ONLY the `.cue` file** into the tool. (Make sure all the `.bin` files remain in the exact same folder). 

Here is what happens in the background:
1. The compression engine opens the tiny `.cue` map.
2. It reads the names of all the `.bin` files and automatically pulls all of them in from the surrounding folder.
3. It seamlessly stitches all the game data and music files together, applies heavy FLAC and LZMA compression, and spits out a **single, unified `.chd` file**.

You get to keep all the CD-quality music, but it takes up 40% less space and reduces your messy folder down to just one perfect file!
