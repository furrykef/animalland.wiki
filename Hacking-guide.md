The font is a 1bpp raw file named vwf.bin. It can be edited in tools such as Tile Layer Pro and Tile Molester. The width of each character is defined in chars.py.

The "no" symbol (a circle with a slash through it) appears in the font for characters that correspond to control codes; it's useless to put anything there except as an easter egg. (It's possible we didn't find all of 'em, so always check to see if your special character will display.) The character `<mnl>`, which is $10 in screen encoding and $90 in script encoding, is also a control code for menus, though it's blank, because it also gets displayed (as a space).

Use `\` in the script to make a letter bold, `\l\i\k\e \t\h\i\s`. Not all characters have a bold version, mostly just letters and a few symbols. Use `\\` with uppercase letters to use a monospace font, `\\L\\I\\K\\E \\T\\H\\I\\S`. This is intended for passwords.

The game's text formatting routine will wrap lines automatically. It will also automatically prompt for a keypress if the text goes past the bottom margin, but the result is often ugly, so I tried my best to make sure this doesn't happen in the script (except in places where it breaks exactly the way I want). I wanted to make it smart enough not to ask for a keypress in the middle of a sentence, but in the end I decided it's not worth the effort. Instead, I took note of passages where this happens and inserted prompts at appropriate places by hand.

## Script
The script is a standard Atlas 1.11 script using UTF-8.

Both the menu commands and especially the main script have a lot of dummied-out entries, usually consisting of one byte and then the `<end>` code. (Sometimes the Japanese text will look like more than one letter, but it's really a one-byte dictionary code that prints more than one letter. The most common of these is probably せんぜ。) These must be left in, because, if you delete them, the game will not be able to count text blocks correctly and you will have your text blocks all mixed up. The byte before the `<end>` does not matter, so long as there is at least one byte there.

Menu commands have to be line-wrapped by hand using the `<mnl>` code. `<mnl>` stands for "menu newline". This code can also be used inside the main script as a non-breaking space, equivalent to the HTML code `&nbsp;`.

It's worth noting that the text is encoded in an odd fashion. This was probably done to keep people from reading the game's text in a hex editor. The game adds $80 to each character in the script before displaying it. Some routines in the ASM code expect a character to be in "script encoding" (having $80 added) and others in "screen encoding" (no $80 added).

## Graphics
Background images are stored in an RLE format as follows.

The first two bytes give the size of the compressed image in bytes, including the size of this header, in little endian. This tells the program how many bytes to skip to get to the next image. Therefore, when replacing an image, this value should **not** be updated even if the new image is smaller.

Next are four blocks of pattern/palette data. The first block is loaded into VRAM location $0000 (region p0 pattern), the second is loaded into $0800 (region p1 pattern), the third is loaded into $2000 (region p0 palette), and the fourth is loaded into $2800 (region p1 palette). Each block starts with a one-byte header that indicates how many tiles to skip. For instance, if the first byte of the second block is 8, the data will be written to $0840, eight tiles after $0800.

The pattern/palette data streams are compressed using an RLE scheme using the following binary codes:
* 00000000: denotes end of the pattern data.
* 0nnnnnnn: the next byte is to be output n times (an RLE run). For example, the hex values 03 5a output 5a 5a 5a.
* 1nnnnnnn: the next n bytes are to be copied verbatim. For example, the hex values 83 7c 24 02 output 7c 24 02.

(Note: The RLE encoder used in the original game uses RLE to encode runs of two bytes, which is inefficient, so it is quite easy to make new graphics fit in the same space as the old by using RLE only for repetitions of three or more bytes, as gfxcompress.py does.)

Finally, after the four blocks comes the tilemap, uncompressed. Maps for backgrounds are 19x14, so they'll be 266 bytes. The title screen image is 21x16, so its tilemap will be 336 bytes. When ripping graphics from the original ROM (not a hacked ROM), you can determine the size of the tilemap in an image by assuming all the data between the end of the fourth stream and the end of the image (going by the length in the image header) is the tilemap.

To rip graphics, use gfxrip.py. Give the offset of the graphic starting at the header. If you give the name of the graphic as "foo", this will result in foo.1.bin, foo.2.bin, foo3.bin, foo.4.bin, foo.log, and foo.map. The first four of these are pattern data; the logfile gives the header for each block as well as other info; and the .map file contains the tilemap. The pattern data files are all uncompressed. To reinsert graphics, the pattern data must first be compressed with gfxcompress.py. If an uncompressed file is called foo.1.bin, we call the recompressed file foo.comp.1.bin.

Editing the title screen is difficult because the code makes some assumptions. In particular, value 01 is special in region p0, and values 01, 0B, 0C, 0D, and 79 are special in p1. Altering these will alter the background, not just the logo. Also note that value 00 is not in the image data for either region.

## The ASM code
The game ROM is loaded into $4000-BFFF. The original game used $4000-7FFF for the game's code and data and $8000-BFFF for the script. This $8000-BFFF region could get switched with every chapter. This means each chapter could have up to 16 KB of text. That's more than we needed, so we decided to make it 12 KB, and filled the remaining 4 KB with code and data, since there wasn't enough space for it in the $4000-7FFF region. Since 4 KB is smaller than a bank, we had to duplicate this 4 KB in every bank that could be loaded in that region. Thus, the code that goes in this region is in multibank.asm, because it's assembled once and then included in several different banks using incbin. The multibank.sym file generated in the process is used to allow animalhack.asm to have access to symbols defined in multibank.asm.

So animalhack.asm mainly applies hacks to the original ROM code, and multibank.asm includes code and data that doesn't fit into animalhack.asm. Patches frequently take the form of animalhack.asm modifying a few instructions and then branching to somewhere in multibank.asm, since multibank.asm is where all our usable free space is.

It's an ugly system, but it works.
