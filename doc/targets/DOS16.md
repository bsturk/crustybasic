# crustyBASIC on 16 bit DOS

Use `@OPTION TARGET dos16` for the canonical DOS executable profile.
Exact systems include `dos16.exe` and `dos16.com`.

Portable runtime calls are documented in [`../API.md`](../API.md).
This page covers DOS systems, modes, formats, and hardware notes. For
command line target selection and dialects, see
[`../USAGE.md`](../USAGE.md).

## Systems

| System | Output | Notes |
| --- | --- | --- |
| `dos16.exe` | `.exe`, optional `.img` | Generic 16 bit DOS MZ executable. |
| `dos16.com` | `.com`, optional `.img` | Generic 16 bit DOS COM program, loaded at `$0100`. |

In `dos16.exe`, code has its own 64 KB segment (CS). Variables, strings,
tables, the heap and the stack share a second 64 KB segment (DS = SS).
The stack starts at `$FFFE` with 512 bytes reserved. In `ASM`, use
`section .data` for tables accessed through DS and `section .text`
to resume code.

In `dos16.com`, code and data share one segment with the stack.

NASM is the supported assembler. The optional `.img` artifact is a
mountable 360K FAT12 disk image when the DOS floppy helper is
configured. Files staged by a two-path `@INCLUDE_*` form go on that image,
uppercased and trimmed to the DOS 8 character name plus 3 character
extension.

## Basics

| Item | Value |
| --- | --- |
| CPU | 8086 or 386 real mode |
| Text | 80x25 |
| Code storage | RAM |
| String encoding | ASCII, with non ASCII bytes encoded as `?` |
| Newline byte | `$0D` |
| Integer math | 8, 16, and 32 bit integers |
| `REAL` math | Built in fixed point, `Q24_8` by default |
| Elapsed timer | BIOS tick count, about 18.2 Hz |
| Host OS | DOS services are available |

The default build runs on an 8086 or 8088. Use `@OPTION DOS16_CPU 386`
for native 32 bit integer arithmetic on a 386 or later CPU. Both builds
use 16 bit offsets. The 8086 division routines take a 16 bit divisor.

`CPU_LEVEL` reports `CPU_8086`, `CPU_286` or `CPU_386` for the instruction
set available at run time. Compare for equality. `CPU_386` includes later
processors. Use the default build to run the same program on all three.

`BIOS_VIDEO_ADAPTER` identifies the active adapter as `BIOS_MDA`,
`BIOS_CGA`, `BIOS_EGA`, `BIOS_MCGA` or `BIOS_VGA`.

All current DOS systems use a 256 byte string buffer limit.

`READ` supports the full `I32` and `U32` ranges.

`ON_ERROR`, `ON_ERROR OFF`, `ERR`, `RESUME`, and `RESUME_NEXT` support
file error handling. Failed file operations report their file status
through `ERR`; reaching the end of a file does not trigger the handler.

File calls report `FILE_NOT_FOUND`, `FILE_TOO_MANY_OPEN`,
`FILE_ACCESS_DENIED`, `FILE_DISK_FULL` for a short write, and
`FILE_ERROR` for other DOS errors. A disk error such as a drive that is
not ready fails the call with `FILE_ERROR` instead of showing the DOS
Abort, Retry, Fail prompt.

## Direct Memory Access

The default `EXTMEM` provider uses conventional memory outside the
program. `EXTMEM_SUPPORTED`, `EXTMEM_IMAGE_SUPPORTED` and
`EXTMEM_HEAP_SUPPORTED` are `TRUE` for both systems.

```basic
@INCLUDE_FILE ART "art.bin" EXTMEM

IF EXTMEM_AVAILABLE THEN
    PRINT EXTMEM_PEEK(ART_BANK, ART_XADDR)
ENDIF
```

Each asset occupies 1 to 65535 bytes within a 64 KB bank.
`dos16.exe` embeds the assets in the executable. With `dos16.com`,
keep the matching `.res` file beside the program. DOS 3 or later supplies
the program path. The first EXTMEM call loads the occupied part of the
file. `EXTMEM_AVAILABLE` returns zero if loading fails.

`HEAP_ALLOC(size, bank, xaddr)` reserves a separate bank for each block.
DOS rounds the request up to a multiple of 16 bytes. Use only the requested
bytes. `HEAP_FREE bank, xaddr` releases the block to DOS.
`EXTMEM_DETECT_KB` reports the largest free DOS block in whole KB.
Assets, allocated blocks and drawing buffers share conventional memory.

DOS adds byte access overloads with an explicit segment and offset:

```basic
VALUE = PEEK(SEGMENT, OFFSET)
POKEB SEGMENT, OFFSET, VALUE
```

`SEGMENT` and `OFFSET` are `U16`; `VALUE` is `U8`. These access real mode
memory at `SEGMENT * 16 + OFFSET`. They do not change the program's data
segment or subsequent memory accesses. Ordinary `PEEK(OFFSET)` and
`POKEB OFFSET, VALUE` still access the program's data segment.

`MEMMOVE(SRC_SEGMENT, SRC, DST_SEGMENT, DST, COUNT)` copies `COUNT` bytes
forward between segment and offset pairs. All five arguments are `U16`.
The program's data segment is restored after the copy.

| Constant | Type | Value | Memory |
| --- | --- | --- | --- |
| `VIDSEG` | `U16` | `$B800` | Color text video RAM |
| `BDASEG` | `U16` | `$0040` | BIOS data area |

For example, `POKEB VIDSEG, 0, 65` writes an `A` to the first text cell,
and `PEEK(BDASEG, $49)` reads the BIOS video mode byte.

In 80x25 color text mode, segment `$B800` holds character and attribute
byte pairs. Cell `(ROW, COL)` starts at offset `(ROW * 80 + COL) * 2`.
The attribute is `BACKGROUND * 16 + FOREGROUND`, with foreground colors
0 through 15, background colors 0 through 7, and bit 7 controlling blink.
The BIOS data area is at segment `$0040`; offsets `$006C` through `$006F`
hold the live tick count, lowest byte first. Separate byte reads are not
an atomic snapshot of that counter.

## Text And Cells

Programs start in `CONSOLE`, using normal DOS text output.
`DISPLAY CONSOLE` returns to 80x25 text output after graphics.

Clearing, positioning, and cursor visibility use BIOS text services.
Cell display selects BIOS mode 3, 80x25 text with 16 colors.

In bitmap modes, `PRINT`, `PRINT_CHAR`, and text clearing use the active
drawing surface and the `COLOR` pair. Buffered text appears at `GFX_SWAP`
and stays in the background when sprites move. Text uses the BIOS font
and character height for the selected mode.

| Target | Cell color | Cell attributes |
| --- | --- | --- |
| `dos16` | Yes | Yes |

`CELL_COLOR` sets a cell's foreground and gives it the `COLOR`
background. `INVERSE` shows a cell with its colors swapped and `NORMAL`
puts them back. `CELL_COLORS FG, BG` fills the screen and becomes the
`COLOR` pair that `PRINT` uses.

Cell storage is allocated in DOS memory for the active screen and
released when the display mode changes. Allocation failure exits with
code 8.

The shared color constants use the DOS/BIOS 0 through 15 palette.
`ORANGE` maps to `BROWN`, and `GRAY` maps to `LIGHT_GRAY`.

The charset API manages 256 character shapes, with characters 128 through
255 available for custom artwork. Read `CHARSET_BYTES_PER_ENTRY` after
selecting a display. Bitmap glyphs use eight bytes; text glyphs use the
BIOS character height.

Text font changes update existing characters. Redraw bitmap text after
changing its glyphs. Graphics `PRINT` scales custom glyphs to its character
height. Selecting a display restores its normal charset.

## Graphics

The default graphics mode is `BITMAP_HIRES`.

| DISPLAY mode | BIOS mode | Size | Colors | Row bytes | QBasic SCREEN |
| --- | --- | --- | --- | --- | --- |
| `CONSOLE` | DOS output | 80x25 | 16 | | |
| `TEXT_40X25` | 01h | 40x25 | 16 | | |
| `CELL`, `TEXT_80X25` | 03h | 80x25 | 16 | | 0 |
| `TEXT_80X50` | 03h, 8x8 font | 80x50 | 16 | | |
| `CGA_320X200_4` | 04h | 320x200 | 4 | 80 | 1 |
| `CGA_320X200_4_ALT` | 05h | 320x200 | 4 | 80 | |
| `CGA_640X200_2` | 06h | 640x200 | 2 | 80 | 2 |
| `EGA_320X200_16` | 0Dh | 320x200 | 16 | 40 per plane | 7 |
| `EGA_640X200_16` | 0Eh | 640x200 | 16 | 80 per plane | 8 |
| `EGA_640X350_16` | 10h | 640x350 | 16 | 80 per plane | 9 |
| `EGA_640X350_MONO` | 0Fh | 640x350 | 4 attributes | 80 per plane | 10 |
| `VGA_640X480_2` | 11h | 640x480 | 2 | 80 | 11 |
| `VGA_640X480_16` | 12h | 640x480 | 16 | 80 per plane | 12 |
| `BITMAP_HIRES` | 13h | 320x200 | 256 | 320 | 13 |
| `VGA_X_320X240_256` | Mode X | 320x240 | 256 | 80 per plane | |
| `VGA_X_320X400_256` | Mode X | 320x400 | 256 | 80 per plane | |
| `VBE_640X480_256` | VESA 101h | 640x480 | 256 | `GFX_ROW_BYTES` | |
| `VBE_800X600_256` | VESA 103h | 800x600 | 256 | `GFX_ROW_BYTES` | |
| `VBE_1024X768_256` | VESA 105h | 1024x768 | 256 | `GFX_ROW_BYTES` | |

CGA uses segment `$B800`. EGA and VGA graphics start at `$A000`.
VESA modes use the read and write window supplied by the video BIOS.
Test `DISPLAY(VBE_800X600_256)` before drawing. It returns zero if the
mode or a suitable 64 KB window is unavailable.

QBasic `SCREEN 9` maps its 16 pixel colors to the 64 EGA colors with
`PALETTE`.

`PALETTE_SET index, RGB(r, g, b)` changes any of the 256 palette entries
in mode 13h, Mode X and VESA modes, or the 16 pixel colors in modes
10h and 12h on VGA.
Channels range from 0 through 255 and are reduced
to six bits for the VGA DAC. Existing pixels using that index change
color too. `PALETTE_SET index, RED` uses a standard color.
`PALETTE_RESET` restores the display mode's palette without changing
pixels, drawing colors, or active buffers.

### Drawing pages and buffers

Mode X has three pages at 320x240 and two at 320x400. Pages start at
zero. `GFX_PAGE_DRAW 1` directs drawing and `POINT` to page 1.
`GFX_PAGE_SELECT 1` shows that page. `GFX_SWAP` shows the drawing page
and advances drawing to the next page, wrapping back to zero.
Each page keeps its own contents. Use `FRAME_WAIT` before `GFX_SWAP`
to pace presentation.

In CGA modes, `BITMAP_HIRES`, `VGA_640X480_16` and `EGA_640X350_16`,
the first `GFX_SWAP` preserves the picture and starts buffered drawing.
Drawing calls and `POINT` then use the buffer. Later swaps copy the
whole CGA buffer or the changed areas on EGA and VGA. Selecting a
display mode releases the buffer and resumes direct drawing.

CGA uses 16384 bytes of DOS memory. Mode 13h uses 65600 bytes,
EGA 640x350 uses 114800 bytes and VGA 640x480 uses 157440 bytes.
If DOS cannot allocate the buffer, `GFX_SWAP` exits with code 8.

`GFX_BUFFER_INIT` requests the buffer explicitly and returns `TRUE` on
success or `FALSE` when allocation fails. A failed request leaves drawing
direct, so the program can continue without a buffer or select another mode.

In `BITMAP_HIRES`, `VGA.BLIT addr, x, y, w, h, transparent` draws a
rectangle from memory. Supply one palette index per byte, left to right
and top to bottom. Use `TRUE` to skip color zero or `FALSE` to copy every
pixel. Use positive dimensions and keep the rectangle inside the screen.

For horizontal scrolling in `BITMAP_HIRES`, draw into a `HEAP_ALLOC`
bank. Use one byte per pixel. `offset` is a byte offset in the bank and
`pitch` is the number of bytes per row. Keep all rows inside the bank.

* `VGA.STAMP bank, offset, pitch, src, fg, bg` draws an 8 by 8 tile at
  `offset`. Supply eight bytes, leftmost pixel in bit 7.
* `VGA.SHOW_ROWS bank, offset, pitch, scroll, y, h` copies `h` rows
  directly to the screen starting at line `y`. Each row shows 320 pixels
  starting at column `scroll`, wrapping at `pitch`. Use a pitch of at
  least 320 and a scroll value from zero to `pitch - 1`.
* `tail = VGA.MASK(bank, offset, pitch, scroll, x, src, row_bytes, h, ink, save)`
  draws a monochrome sprite into the same rows at screen column `x`.
  Set bits draw `ink`, clear bits leave the background visible. Each
  source row has `row_bytes` bytes, bit 7 first. The sides are clipped
  to the view. Supply a save area in program memory with three bytes per
  set bit. Pass its address as `save` and use the returned address for
  the next sprite.
* After showing the rows, `VGA.RESTORE bank, first, tail` restores
  the covered pixels. Use the original save address and the last address
  returned by `VGA.MASK`.

### CGA colors

In `CGA_320X200_4`, use pixel values 0 through 3 with `COLOR` and `PLOT`. `POINT` returns the pixel value.
The screen starts with black, light cyan, light purple and white.

`PALETTE_SET 0, BLUE` makes pixel 0 blue. Slot 0 takes any of the 16 DOS
colors. Slots 1 through 3 change together. Choose a color from the
matching column to select the whole row.

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| `GREEN` | `RED` | `BROWN` |
| `LIGHT_GREEN` | `LIGHT_RED` | `YELLOW` |
| `CYAN` | `PURPLE` | `LIGHT_GRAY` |
| `LIGHT_CYAN` | `LIGHT_PURPLE` | `WHITE` |

`PALETTE_SET 2, RED` selects green, red and brown. `PALETTE_RESET`
restores the starting colors. Both calls leave pixel values intact.

`CGA_320X200_4_ALT` uses cyan, red and light gray or their bright
variants on an RGB CGA display. Change slot 0 to set the background.
In `CGA_640X200_2`, pixel 0 is black and `PALETTE_SET 1, RED` makes
pixel 1 red.

Each byte holds four pixels in 320 pixel modes or eight in 640 pixel
mode. The leftmost pixel uses the high bits. Even rows
start at offset `$0000` and odd rows at `$2000` in segment `$B800`.
`GFX_CELL_BLIT` takes two bytes per row at 320 pixels or one at 640.

## Scrolling

`SCROLL_SETUP SCROLL_TYPE_SW` selects scrolling in text, EGA and VGA modes.
After `SCROLL_BEGIN`, both scroll granularities are 1: `SCROLL_MOVE`
accepts signed pixel amounts on either enabled axis. Positive X moves
content left; positive Y moves it up. Move one axis and cross at most
one cell boundary per call.

Text scrolling uses VGA panning and preserves character colors and
attributes. Cell dimensions follow the active font, including 80x50
text. Graphics scrolling moves every color plane, preserving all 16 or
256 pixel colors, and uses 8x8 cells.

Each enabled axis reserves one backing cell for incoming content.
Use `SCROLL_BUFFER_COLUMNS`, `SCROLL_BUFFER_ROWS`,
`SCROLL_VIEW_COLUMNS`, and `SCROLL_VIEW_ROWS` for the active dimensions.
Fill the edge returned by `SCROLL_MOVE` with `SCROLL_CELL_PUTC` or
`SCROLL_CELL_COLUMN`, then call `SCROLL_PRESENT`. The four argument
`SCROLL_CELL_PUTC` selects the foreground color; the background comes
from `COLOR`.

`SCROLL_BEGIN` retains the current picture. Graphics drawing continues
in the retained buffer; use `SCROLL_PRESENT` to show the scrolled view.
Text writes to the scrolling surface use `SCROLL_CELL_PUTC` and
`SCROLL_CELL_COLUMN`. `SCROLL_CLOSE` restores the full view and text
cursor settings. Graphics buffering remains active until the next
`DISPLAY` call.

Text scrolling requires VGA and uses about 3, 6, or 12 KB of DOS
memory. Graphics uses the drawing buffer sizes listed above. Selecting
another display mode releases the buffer. Allocation failure exits with
code 8.

## Images

Native image display supports:

| Target | Format | Accepted files |
| --- | --- | --- |
| `dos16` | `IMAGE_FMT_CGA4` | Indexed PNG/PCX, CGA mode 4 BSAVE, or raw 16384 byte dumps |
| `dos16` | `IMAGE_FMT_VGA256` | Indexed PNG/PCX, 320x200 with 256 colors |
| `dos16` | `IMAGE_FMT_EGA16` | Indexed PNG/PCX, 640x350 with 16 colors |
| `dos16` | `IMAGE_FMT_VGA16` | Indexed PNG/PCX, 640x480 with 16 colors |

Select VGA images with `@INCLUDE_IMAGE PICTURE "picture.pcx" AS vga256`.
Use `AS cga4` for CGA; it is also the default when `AS` is omitted.
Select planar images with `AS ega16` or `AS vga16`. Smaller sources are
centered in the selected display. PNG input uses 8 bit indexed color.
VGA images preserve the source palette, with RGB channels reduced to six
bits. EGA colors are rounded to its palette of 64 colors. Each format selects
its display mode when loaded.

`IMAGE_FMT_CGA4` uses B800 dump order. On generic DOS the aux byte is
the raw CGA color select value for port `3D9h`.

`IMAGE_LOAD(path$)` reads converted native image files from DOS storage.
Raw and RLE8 packed images stream directly to video memory. Converted
images use RLE8 when it makes them smaller. VGA256 data contains 64000
pixel bytes and 768 palette bytes before compression. Planar images store
four planes followed by 16 EGA palette bytes or 48 VGA palette bytes.

Embedded images use space in the data segment.

CGA images, packed or unpacked, support wipes and slides in all four
directions, splits, fade in and out, and dissolves with 1, 2, 4, or 8
pixel square blocks. Packed effects use a temporary 16 KB DOS memory
block and return 0 when DOS cannot supply it. CGA wipes, slides and
splits move in steps of eight pixels.
CGA fades use four levels of pixel density. Fade out and dissolve out work
on the current CGA screen, including images loaded with RLE8 packing.

VGA images, packed or unpacked, support the same wipes, slides, splits,
and dissolves. These effects decode the image into a 64 KB block of DOS
memory and return 0 when DOS cannot supply it. VGA fades step the palette
through four levels from or to black. In programs with VGA images or no
images, fade out and dissolve out also work on any `BITMAP_HIRES` screen.

## Sprites

Software sprites use 8x8 tiles in `BITMAP_HIRES` and all three CGA modes.
On CGA, `SPRITES_ON` starts buffering. `GFX_SWAP` copies the background
and draws the sprites over it. `POINT` reads the background.

| Feature | Value |
| --- | --- |
| Sprite count | Selected by `SPRITE_COUNT`, default 8 |
| Size | Pixels for VGA multicolor pictures, multiples of 8 for tiles |
| Data bytes | 8 per tile in one color, 64 in VGA multicolor |
| Surface | Pixel |
| Collision | Sprite masks and background scenery |
| Flip | Horizontal and vertical, per sprite |
| Expansion | Double width and height independently |
| Priority | In front of or behind background pixels |

Sprites start in `SPRITE_MODE_HIRES`. Each set bit draws the color chosen
by `SPRITE_COLOR`. A clear bit is transparent.

In `BITMAP_HIRES`, select `SPRITE_MODE_MULTICOLOR` for one VGA palette
index per pixel. Zero is transparent. Values 1 through 255 draw those
palette colors.

```basic
CONST GEM[15] AS U8 = % PIXELS
    .FF.
    FAAB
    BAA9
    .99.
END%

DISPLAY BITMAP_HIRES
SPRITES_ON
SPRITE_MODE 0, SPRITE_MODE_MULTICOLOR
SPRITE_DATA 0, 4, 4, ADDR GEM
SPRITE_MOVE_TO 0, 100, 80
SPRITES_FLUSH
```

`SPRITE_DATA id, width, height, addr` reads consecutive rows. Give the
width and height in pixels. `SPRITE_DATA id, addr` reads one 8x8 tile.
`SPRITE_DATA_TILES` takes dimensions in tiles, with 64 bytes per
multicolor tile.

You can mix both modes on screen. `SPRITE_DATA_8X8` selects one color
for that sprite. Use `@OPTION SPRITE_DEFAULT_MODE SPRITE_MODE_MULTICOLOR`
to start all VGA sprites in multicolor mode.

In `BITMAP_HIRES`, sprites compose into off screen buffers when page flip
support is enabled, then copy touched rectangles after the frame wait.
`SPRITE_DATA_TILES` stores tiles left to right and then top to bottom.
`SPRITE_FLIP_X` and `SPRITE_FLIP_Y` mirror the whole shape without changing
its source data. `SPRITE_EXPAND` doubles either or both dimensions.
Sprites are clipped at the right and bottom edges.
`SPRITE_PRIORITY` with a true flag leaves foreground scenery visible. A
background pixel matching the current `COLOR` background lets the sprite
show through.

`SPRITE_HIT` reports overlapping sprite mask pixels. `SPRITE_HIT_BG`
checks scenery against the current background color. Both queries use the
current recorded sprite settings and respect masks, flips, expansion,
and screen edges.

## Tile

The DOS16 target uses the generic tile runtime.

| Target | Default backend | Cell tiles | Bitmap tiles | Tile colors |
| --- | --- | --- | --- | --- |
| `dos16` | `TILE_BITMAP` | Yes | Yes | Yes |

Tile definitions, blocks, and colors are available through the generic
runtime. Tile kernels are not available on these targets.

## Input

| Capability | Value |
| --- | --- |
| Keyboard | Yes |
| Joystick ports | 2 |
| Buttons | 2 per port |
| Stick type | Analog, exposed through digital direction masks |
| Paddle axes | 4 |
| Paddle range | 0 through 255 |
| Keypad ports | 0 |
| Keypad `INPUT` | No |
| Mouse buttons | Up to 3 through a DOS mouse driver |

Keyboard input uses BIOS `int 16h` and is nonblocking. Lowercase
letters are normalized to uppercase. Extended arrow keys return the
portable cursor bytes.

Mouse input uses a Microsoft compatible DOS driver. `MOUSE_X`, `MOUSE_Y`,
and `MOUSE_POSITION` use graphics pixels, including 320x200 modes.
`MOUSE_STATE` uses bits 0, 1, and 2 for left, right, and middle buttons.
`MOUSE_SHOW` and `MOUSE_HIDE` control the pointer.

Joystick and paddle input use BIOS joystick services. Digital joystick
reads threshold the analog axes with the default deadzone value of 48,
and paddle reads return the raw axis value.

## Sound

Programs start with the PC speaker on voice 0. Any nonzero volume turns
the speaker on. `TONE`, `BEEP`, and QBasic `PLAY` use the speaker.

`TONE` and 2 argument `BEEP` durations count BIOS ticks, about 55 ms
each. `BEEP` rounds its milliseconds to whole ticks. The period is the
speaker timer divisor, 1193180 divided by the frequency in Hz.

QBasic `PLAY` supports notes, rests, octaves, tempo, note lengths, dotted
notes, and articulation. `MB` queues `PLAY` and QBasic `SOUND` in the
background; `MF` waits for playback to finish. Note timing follows the BIOS timer, about 55 ms per tick.

### Sound Blaster

Call `SOUNDBLASTER_ENABLE(base_port, irq, dma)` with the card settings.
A DOS `BLASTER` setting of `A220 I5 D1` means port `$220`, IRQ 5, DMA 1.

```basic
@INCLUDE_AUDIO CHIME "chime.wav"

IF SOUNDBLASTER_ENABLE($220, 5, 1) THEN
    PLAY_NOTE 0, NOTE_C4, SOUND_VOLUME_HIGH
    IF AUDIO_LOAD(ADDR CHIME_AUDIO) THEN
        OK = AUDIO_PLAY
    ENDIF
ENDIF
```

The call returns 1 when the DSP responds and selects the card for sound
and audio. Selecting the card unloads the previous sample. A return of 0
selects native sound. Use the configured hardware
IRQ and 8 bit DMA channel (0, 1, or 3). For the AT cascade use IRQ 9,
and for an XT card on IRQ 2 use 2.

`PLAY_NOTE` and its shape and duration variants play OPL2 voices
0 through 8, with notes 36 through 95 and volume 0 through 15.
Each voice starts with an FM instrument. Use `OPL2.WRITE reg, value`
to program its operators. `SOUND_OFF voice` releases one note and
`SOUND_ALL_OFF` releases all nine. `SOUND_VOICES` and `SOUND_VOLUME_MAX`
describe the card's maximums.

`@INCLUDE_AUDIO` prepares a PCM WAV as unsigned 8 bit mono. Use sample
rates from 4000 to 22050 Hz. `AUDIO_PLAY` starts the loaded sample in the
background while FM notes continue. `AUDIO_STOP` keeps the sample for
replay. `AUDIO_UNLOAD` releases it. `SOUNDBLASTER_DISABLE` stops the card,
unloads the sample, and selects native sound again.

## Timing

Frame waits poll the vertical retrace status bit with a timeout. The
runtime tick source is the BIOS tick count at `0040:006C`. The true
rate is about 18.2065 Hz, and the midnight reset is compensated for one
crossing.

`DELAY` counts milliseconds on the PC timer, so it runs the same on any
CPU speed.

## Files

File opens use the current drive by default. `FILE_DEVICE 0` selects A,
`FILE_DEVICE 1` selects B, `FILE_DEVICE 2` selects C, and so on. A drive
letter in the path takes precedence.

The DOS file provider uses DOS `int 21h` file handles. Read, write,
append, update, and directory modes are supported. Directory paths use
DOS wildcards; read names with `FILE_READ_LINE` until `FILE_EOF`. Each
channel maintains its own listing. Native opens use `AUX1` as the mode
value and ignore `AUX2`. File channels run from 0 to 15, and up to 15 files
can be open at once when `FILES=` in `CONFIG.SYS` allows it.

Reading takes 4 KB of DOS memory for the channel buffers, released when
the last file closes. If DOS cannot provide it, the read reports
`FILE_ERROR`.

`FILE_SEEK` sets an absolute byte offset. `FILE_POSITION` returns the
zero based offset of the next byte the program will read as `U32`.

`FILE_COMMAND` reports its result through `FILE_STATUS(channel)` and
ignores `AUX1` and `AUX2`:

| Command | Path |
| --- | --- |
| `FILE_COMMAND_DELETE` | File to delete |
| `FILE_COMMAND_RENAME` | Old and new paths separated by a pipe character |
| `FILE_COMMAND_MKDIR` | Directory to create |
| `FILE_COMMAND_RMDIR` | Empty directory to remove |

## Command Line

`ARG` and `ARG_COUNT` read the command tail DOS keeps for the program,
up to 127 characters. In QBasic listings, `COMMAND$` returns the
arguments in uppercase, separated by single spaces.

`ARG_PROGRAM` returns the full path DOS loaded the program from, such as
`C:\GAMES\FOOBAR.EXE`, on DOS 3 and later. On DOS 2 it returns `""`.
