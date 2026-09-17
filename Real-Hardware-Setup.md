# Real Hardware Setup (PSP & PS2)

If you intend to play your compressed games on actual, physical retro consoles, you **must use the ZSO format**. However, out of the box, real consoles do not know how to read compressed files. You will need to ensure your console is running modern custom firmware.

---

## PlayStation Portable (PSP) Hardware
To play `.zso` files on a real PSP or PSP Go, you need to be running **ARK-4** or **ARK-5** Custom Firmware (CFW).

Older legacy firmwares like PRO-C or ME do not support ZSO natively because the LZ4 decompression engine did not exist when they were created. 
The developers of ARK completely rebuilt the PSP's disc driver (called *Inferno V2*) specifically to support `.zso` natively. 

**How to play:** If your PSP is running ARK, simply drop the `.zso` files straight into your `ISO` folder on your Memory Stick, and they will boot flawlessly without the lag spikes associated with older CSO files.

---

## PlayStation 2 (PS2) Hardware
To play `.zso` files on a real PS2, you must use **Open PS2 Loader (OPL)**. 
*Note: You must be running **OPL v1.2.0 Beta** or newer, as stable 1.1.0 builds do not have ZSO support built-in.*

### Why ZSO is a breakthrough for the PS2
The PS2 console only has ancient USB 1.1 ports, which are incredibly slow. If you try to play a standard, uncompressed `.iso` off a USB stick, the game's video cutscenes (FMVs) will often stutter or lag because the USB port cannot push the heavy data fast enough into the console's RAM.

Because `.zso` files are highly compressed, **less physical data has to travel through that slow USB port**. The PS2's CPU is surprisingly powerful, and it can unzip the LZ4 data much faster than the USB port can transfer uncompressed data. 
This means that using `.zso` off a USB stick can actually **cure video stuttering** and significantly speed up your loading times!
