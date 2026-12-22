# crustyBASIC on Commodore VIC-20

Use `@OPTION TARGET vic20` for the default unexpanded VIC-20 profile, or
select an exact RAM configuration with `@OPTION SYSTEM`, e.g. `vic20.3k`.

Portable runtime calls are documented in [`../API.md`](../API.md). This page
covers VIC-20 systems, memory layouts, display modes, formats, and hardware
notes. For command-line target selection and dialects, see
[`../USAGE.md`](../USAGE.md).

## Systems

| System | Default output | Notes |
| --- | --- | --- |
| `vic20.orig` | `.prg` | Unexpanded VIC-20, vic20 TARGET defaults to this |
| `vic20.3k` | `.prg` | 3K RAM expansion |
| `vic20.8k` | `.prg` | 8K RAM expansion in BLK1 |
| `vic20.16k` | `.prg` | 16K RAM expansion |
| `vic20.24k` | `.prg` | 24K RAM expansion |
| `vic20.32k` | `.prg` | 32K RAM expansion in BLK1, BLK2, BLK3, and BLK5 |

All profiles use the VIC-20 KERNAL and BASIC V2 ROMs. `REAL` uses the BASIC
ROM, and text output supports Commodore control codes.

Use `--set optimize=speed --set math-real=target` for faster addition,
subtraction, and multiplication with the BASIC five byte floating point
format. The required routines occupy extra program RAM. Rounding can differ
from ROM results. Division and transcendental functions use ROM;
`optimize=size math-real=target` uses ROM throughout.

The unexpanded profile has limited RAM. It is suitable for small
text programs; custom images and software sprites generally require a RAM
expansion.

## Memory

These addresses are relevant when converting an existing BASIC listing,
installing a custom character set, or loading a native image format.

| Item | `vic20.orig` | `vic20.3k` | `vic20.8k` | `vic20.16k` | `vic20.24k` |
| --- | --- | --- | --- | --- | --- |
| Code starts at | `$1010` | `$0410` | `$1210` | `$1210` | `$1210` |
| Program RAM ends at | `$1DFF` | `$1DFF` | `$3FFF` | `$5FFF` | `$7FFF` |
| `SCREEN_BASE` | `$1E00` | `$1E00` | `$1000` | `$1000` | `$1000` |
| `COLOR_BASE` | `$9600` | `$9600` | `$9400` | `$9400` | `$9400` |

`SCREEN_BASE` and `COLOR_BASE` follow the selected system. Programs should
use these constants instead of fixed addresses.

`vic20.32k` keeps code in `$1210-$7FFF` and places variables and the
heap in the extra 8 KB at `$A000-$BFFF`. Screen and color addresses
match `vic20.24k`. PRG and disk loading initialize the extra RAM
automatically. The expansion must have BLK5 RAM enabled.

If imported data requires a fixed memory range, relocate the program with
`@OPTION START_CODE` and `@OPTION START_DATA`. `@OPTION START_PROGRAM` is
only required when the BASIC launcher overlaps that range.

A `PROC` can call itself, directly or through another `PROC`. Each
nested call uses the CPU stack, so keep recursion shallow.

Use `CHARSET_COPY_DEFAULT`, `CHARSET_INSTALL`, and `CHARSET_DEFINE` for custom
characters. The default charset occupies `$1800-$1BFF`. Use
`@OPTION CHARSET_BASE address` to select a 1K aligned page in
`$1000-$1FFF` clear of the text screen. Character sprites use the same
page. Code, data and the heap stay outside the reserved area.

A RAM character set holds 128 glyphs. Reverse video (`{RVS_ON}`, `INVERSE`)
and the blinking cursor need the ROM set; `CHARSET_RESET` returns to it.

## Colors

Cells show eight colors: `BLACK`, `WHITE`, `RED`, `CYAN`, `PURPLE`,
`GREEN`, `BLUE` and `YELLOW`, and `STD_COLORS` holds exactly those.
`ORANGE` and the `LIGHT_` colors are background colors: `BACKGROUND_COLOR`
takes them, a `LIGHT_` color used for a cell drops to its base color, and
`ORANGE` or `LIGHT_ORANGE` used for a cell is a compile error. There is no
gray or brown, so those names do not exist on this target.

## Display modes

The VIC-I displays a 22 by 23 character grid. Each cell is 8 by 8 pixels,
giving a visible character area of 176 by 184 pixels.

Portable display modes map as follows:

| Portable mode | VIC-20 mode | Result |
| --- | --- | --- |
| `CELL` | `VIC_TEXT` | Normal 22x23 character screen |
| `CELL_MULTICOLOR` | `VIC_CELL_MULTICOLOR` | 22x23 multicolor character screen |
| `BITMAP_HIRES` | Not available | `DISPLAY` returns `0` |
| `BITMAP_LORES` | Not available | `DISPLAY` returns `0` |
| `BITMAP_MULTICOLOR` | Not available | `DISPLAY` returns `0` |

`CELL` is the default. Calling `DISPLAY` without an argument also selects it.
Portable programs should use `CELL` or `CELL_MULTICOLOR`.

The native VIC-20 mode names are:

| VIC-20 mode | Value | Size | Colors | Notes |
| --- | --- | --- | --- | --- |
| `VIC_TEXT` | `$80` | 22x23 cells | One of 8 foreground colors per cell, plus one shared background | Normal VIC-I character mode, equivalent to portable `CELL` |
| `VIC_CELL_MULTICOLOR` | `$81` | 22x23 cells | Four colors in each multicolor character | VIC-I multicolor character mode, equivalent to portable `CELL_MULTICOLOR` |
| `VIC_CELL_MULTICOLOR_20X12` | `$82` | 20x12 cells | Four colors in each multicolor character | Double height characters that cover 160x192 pixels, the layout MINIPAINT images use |

`CELL` and `VIC_TEXT` select the same hardware mode. `CELL_MULTICOLOR` and
`VIC_CELL_MULTICOLOR` also select the same hardware mode. `DISPLAY_MODE`
retains the mode name passed to `DISPLAY`, allowing portable and VIC-20 mode
names to be distinguished.

The 22 column modes report `DISPLAY_WIDTH = 22` and `DISPLAY_HEIGHT = 23`.
`VIC_CELL_MULTICOLOR_20X12` reports 20 by 12. In each multicolor mode, each
character row contains four pixels. Each pixel is
encoded with 2 bits and displayed at double width. The four colors are the
shared background, shared border, shared auxiliary color, and the cell
foreground.

`DISPLAY mode` returns `1` for all four 22 column names.
`DISPLAY_HAS_MODE(mode)` reports support without changing the current mode.
`DISPLAY_MODE_COLOR_COUNT` returns `4` for the three multicolor names and `0`
for the two normal character names.

`VIC_CELL_MULTICOLOR_20X12` fills the screen with characters `$10` to `$FF`,
running down each column, so each cell has its own 8x16 pixel pattern. The
patterns live at `$1100` to `$1FFF` and the cell colors at `$9400`. The mode
takes `$1000` to `$1FFF`, so it needs `vic20.8k` or larger with the program
starting above it, for example with `@OPTION START_CODE $2000`. Otherwise
`DISPLAY` and `DISPLAY_HAS_MODE` return `0` for it. Loading a MINIPAINT image
also selects it.

Changing modes does not clear the screen. Call `CLS` to clear it. Switching
to a multicolor mode marks the screen cells as multicolor. Switching to
either normal character name returns them to normal character color.

The VIC-20 has no bitmap display mode. `PLOT`, `POINT`, and mixed text and
bitmap displays are not available. Graphics use cells, tiles, custom
characters, or software sprites.

## Scrolling

Pixel scrolling uses a 16x16 cell view in `CELL`, `CELL_MULTICOLOR`,
`VIC_TEXT`, and `VIC_CELL_MULTICOLOR`. It requires a RAM program on
`vic20.8k` or larger. Use `@OPTION START_CODE $2000`
to leave the display memory free.

`SCROLL_BEGIN SCROLL_AXIS_BOTH` starts scrolling. Use `SCROLL_AXIS_X` or
`SCROLL_AXIS_Y` for one axis. The backing buffer is 17x17 cells, with an
extra row and column for incoming content. `SCROLL_MOVE dx, dy` accepts
native pixel distances, including one pixel. In multicolor mode one
horizontal pixel spans two normal dots. Move one axis and cross at most
one cell boundary per call.

Fill the returned edge with `SCROLL_CELL_PUTC` or `SCROLL_CELL_COLUMN`,
then call `SCROLL_PRESENT`. The four argument `SCROLL_CELL_PUTC` sets
the cell's foreground color; the three argument form uses the current
text color. Cell colors move at cell boundaries.

Scrolling renders characters in assembly and can take several frames
per update. It reserves `$1000-$17FF` and `$1E00-$1FFF`, plus roughly
5 KB of working RAM. `SCROLL_CLOSE` restores the normal screen layout
and places the scrolled cells at its top left.

## Colors

The VIC-I has 16 colors. Background and auxiliary colors can use all
16. Border and character foreground colors are limited to values 0 through
7.

| Value | VIC-20 color | crustyBASIC constant |
| --- | --- | --- |
| `0` | Black | `BLACK` |
| `1` | White | `WHITE` |
| `2` | Red | `RED` |
| `3` | Cyan | `CYAN` |
| `4` | Purple | `PURPLE` |
| `5` | Green | `GREEN` |
| `6` | Blue | `BLUE` |
| `7` | Yellow | `YELLOW` |
| `8` | Orange | `ORANGE` |
| `9` | Light orange | `LIGHT_ORANGE` |
| `10` | Pink | `LIGHT_RED` |
| `11` | Light cyan | `LIGHT_CYAN` |
| `12` | Light purple | `LIGHT_PURPLE` |
| `13` | Light green | `LIGHT_GREEN` |
| `14` | Light blue | `LIGHT_BLUE` |
| `15` | Light yellow | `LIGHT_YELLOW` |

crustyBASIC uses portable color constants, so their names do not always
match the VIC-20 names. `LIGHT_RED` selects pink.

In multicolor mode, every cell has its own foreground color. The background,
border, and auxiliary colors are shared by the whole screen.

```basic
DISPLAY VIC_CELL_MULTICOLOR
CELL_COLOR 10, 5, YELLOW
CELL_COLORS WHITE, BLACK, RED, CYAN
```

`CELL_COLOR` changes the foreground of the cell at column 10, row 5 to
yellow.
`CELL_COLORS` then sets every cell's foreground to white, the shared background to
black, the shared border to red, and the shared auxiliary color to cyan.

Direct VIC-I color control uses the following ranges:

| Use | Range | Where it lives |
| --- | --- | --- |
| Cell foreground | `0..7` | Color RAM |
| Cell multicolor selection | Bit 3 | Color RAM |
| Background | `0..15` | High nibble of `VIC.COLOR` |
| Border | `0..7` | Low bits of `VIC.COLOR` |
| Auxiliary color | `0..15` | High nibble of `VIC.VOLUME` |

```basic
@OPTION TARGET vic20

BG     = LIGHT_BLUE
BORDER = BLUE
AUX    = LIGHT_RED

VIC.COLOR  = (BG * 16) + BORDER
VIC.VOLUME = (AUX * 16) + (VIC.VOLUME & 15)

' set one cell to multicolor with a red foreground
POKEB COLOR_BASE + 5 * TEXT_WIDTH + 10, 8 + RED
```

## Text, cells, and custom characters

Text, cells, and tiles use the same 22 by 23 character screen.

`TEXT_ENCODING` defaults to `UPPER_CASE`: `A-Z` maps to `$41-$5A`,
`a-z` maps to `$61-$7A`, and a newline maps to `$0D`. This suits the
uppercase and graphics character set used by BASIC at power on.

For both letter cases, use `@OPTION TEXT_ENCODING MIXED_CASE` and
`PRINT "{LOWER}";`. This encoding maps `A-Z` to `$C1-$DA` and `a-z`
to `$41-$5A`. `UPPER` and `LOWER` string functions follow the encoding.

Startup preserves the selected letter case. Printing `{LOWER}` selects
mixed case; `{UPPER}` selects uppercase and graphics. These controls
affect the whole screen. Returning to BASIC keeps that selection.

The `cbm_basic_vic20` dialect also maps `~` to `$FF` for VICE petcat listings.

See [CBM text escapes](CBM_TEXT.md) for named controls, colors, and graphics.

Use `{$NN}` for an exact byte value. The following named escapes cover common
screen controls:

| Escape | Result |
| --- | --- |
| `{RETURN}`, `{ENTER}` | Return, `$0D` |
| `{TAB}` | Four spaces |
| `{CLEAR}`, `{CLR}` | Clear screen |
| `{HOME}` | Move to the home position |
| `{LOWER}`, `{TEXT_LOWER}` | Select the lower character set |
| `{UPPER}`, `{TEXT_UPPER}`, `{GRAPHICS}` | Select the upper and graphics character set |
| `{LEFT}`, `{RIGHT}`, `{UP}`, `{DOWN}` | Move the cursor |
| `{RVS_ON}`, `{RVS_OFF}` | Turn reverse video on or off |

## VIC-I registers

The `VIC` namespace provides direct access to VIC-I registers. Use the
portable APIs for common operations and `VIC.*` names for direct hardware
control.

| Name | What it controls |
| --- | --- |
| `VIC.SCREEN_X`, `VIC.SCREEN_Y` | Screen position |
| `VIC.COLUMNS`, `VIC.ROWS` | Screen size and character height bits |
| `VIC.RASTER` | Current raster line |
| `VIC.CHAR_BASE` | Screen and character memory selection |
| `VIC.LIGHT_PEN_X`, `VIC.LIGHT_PEN_Y` | Light pen position |
| `VIC.POT_X`, `VIC.POT_Y` | Paddle values |
| `VIC.SOUND1`, `VIC.SOUND2`, `VIC.SOUND3` | Bass, alto, and soprano voices |
| `VIC.NOISE` | Noise voice |
| `VIC.VOLUME` | Master volume and auxiliary color |
| `VIC.COLOR` | Background, reverse mode, and border color |

```basic
VIC.COLOR  = $1B
VIC.VOLUME = 15
VIC.SOUND3 = $E0
```

## Images

The VIC-20 image API supports three source formats:

| Input | Format | Display size | Notes |
| --- | --- | --- | --- |
| Indexed PNG or PCX | `IMAGE_FMT_VIC_I_CELLS` | 176x184 | Converted to VIC-I custom characters |
| FCBPaint | `IMAGE_FMT_VIC_I_FCBPAINT` | 168x192 | Native VIC-20 format, PAL only |
| MINIPAINT | `IMAGE_FMT_VIC_I_MINIPAINT` | 160x192 | Native VIC-20 format |

`@INCLUDE_IMAGE` prepares any of these formats during the build. Images can be
embedded in the program or stored in a prepared `.img` file for
`IMAGE_LOAD`. See the [image API](../API.md#image) for the shared include and
loading forms.

Image display requires expanded RAM or a cartridge build. It is not available
to an unexpanded `vic20.orig` PRG.

All three formats support wipes, slides, four step fades, and dissolves.
Both uncompressed and RLE8 images work. Dissolve block sizes are 1, 2, 4,
and 8 native pixels.

Cell images move in 8x8 character steps. Repeated copies of a character
dissolve together. MINIPAINT moves in 4x16 native pixel cells. FCBPaint
moves in 4x8 native pixel cells; its raster colours stay fixed during slides.
MINIPAINT and FCBPaint count each multicolour pixel pair as one native pixel.

FCBPaint keeps control until Space after loading or an incoming effect.
Outgoing effects blank the display and return when finished. Fades briefly blank it
between levels while updating the raster colours.

Cell effects keep a 1012 byte screen buffer; incoming dissolves also keep
1024 bytes of character data. MINIPAINT and FCBPaint share a 4096 byte
effect buffer. Allow room for the source image and the displayed image too.
For cell images on expansions of 8K or more, use `@OPTION START_CODE $2000`
to leave room for the character set. Native paint formats need their own
memory layout.

## Software sprites

The VIC-20 has no hardware sprites. Portable sprite calls draw movable shapes
with custom characters. RAM programs need a 3K or larger expansion. Each sprite
draws into its own block of `n` characters, where `n` comes from
`@OPTION SOFT_SPRITE_GLYPHS n` (default 4); with `SPRITE_DOUBLE_BUFFER`
each sprite has a block for each page. Blocks fill the custom characters
above any `TILE_ACTIVE_COUNT` tiles, ending at code 127. Blocks that do not
fit there take the built-in characters just below code 96, which the
program can then no longer print. Each covered cell takes one character; a
shape covering more than `n` cells is not drawn.

| VIC-20 limit | Value |
| --- | --- |
| Horizontal position | Every pixel |
| Vertical position | Every pixel |
| Colors | One foreground color for each sprite |
| Collision | Sprite to sprite and sprite to background checks |
| Updates | Applied by `SPRITES_FLUSH` |
| Sprite slots | Four by default, selected by `SPRITE_COUNT` |

`SPRITES_FLUSH frames` prepares sprites, then waits for the requested
interval before displaying them at the bottom border. Preparation time
counts toward the interval. `SPRITES_FLUSH 2` gives updates two video
frames apart when drawing keeps up: about 30 Hz on NTSC or 25 Hz on PAL.
This form handles frame waits itself. `SPRITES_FLUSH 0` draws without waiting.

## Input

| Feature | VIC-20 support |
| --- | --- |
| Keyboard | Yes |
| Individual held keys | Yes, through `KEY_HELD` |
| Joystick ports | 1 |
| Buttons | 1 |
| Paddles | 2 axes |
| Keypad | No |
| Mouse | No |

The joystick is port 0. Other port numbers read as neutral. Paddle axes 0
and 1 read `VIC.POT_X` and `VIC.POT_Y`. There is no separate paddle trigger,
so trigger reads return released.

`KEY_HELD` checks the keyboard without consuming typed input.

## Timing

`FRAME_WAIT` follows the video refresh: 60 Hz on NTSC, 50 Hz on PAL. It
returns at the start of the bottom border, and `SPRITES_FLUSH` draws at
that same point, so a loop that calls both spends one frame per pass.
`TICKS` uses the KERNAL clock, which runs at 60 Hz on both NTSC and PAL.
`TICKS_HZ` is 60.

## Sound

`@INCLUDE_AUDIO` accepts VIC-TRACKER 2.0 T1 modules with up to 14 songs.
Use the PAL or NTSC single frame mode that matches the program. Select a
song with `AUDIO_PLAY(song)` and call `FRAME_WAIT` to advance playback.

RAM programs with a memory expansion and cartridge programs can load a
prepared CBA from disk with `AUDIO_LOAD(path$)`. The whole file must fit
in the free heap. `AUDIO_STOP` keeps it in RAM for replay and
`AUDIO_UNLOAD` frees it.

The four sound voices map directly to VIC-I:

| Voice | VIC-I register | Sound |
| --- | --- | --- |
| `0` | `VIC.SOUND3` | Soprano |
| `1` | `VIC.SOUND2` | Alto |
| `2` | `VIC.SOUND1` | Bass |
| `3` | `VIC.NOISE` | Noise |

## Files

`FILE_LOAD_PROGRAM(path$)` loads a PRG from disk device 8 using its
stored address. `FILE_LOAD_PROGRAM(path$, dst)` uses `dst` instead.
Both skip the two address bytes and load the remaining file through
KERNAL LOAD. They return zero on success or the KERNAL error code,
without running the loaded code.

`FILE_OPEN` defaults to disk device 8. `FILE_DEVICE 9` selects drive 9
and `FILE_DEVICE 8` switches back.

`OPEN_CH`, `CLOSE_CH`, `GET_CH`,
`PUT_CH`, `PRINT_CH_STR`, `ST`, and `CMD_CH` provide direct KERNAL channel
access and support other device numbers.

## Dialect

`cbm_basic_vic20` follows Commodore BASIC V2 type suffixes. A bare numeric
name, `!`, or `#` is `REAL`; `%` is a 16 bit integer; and `$` is a string.

Commodore BASIC listings often use POKEs to locations 51/52 and 55/56 to
reserve memory. The dialect recognizes fixed values and reserves the matching
top of RAM. Calculated or incomplete values produce a warning requesting an
explicit `@OPTION RAM_TOP $xxxx`.

A program that continues past reserved memory produces a file that also
covers that memory, and the build warns. Anything loaded there before the
program is overwritten.

Use `RAND(N)` for a portable bounded integer. Compatibility `RND` follows the
dialect's Commodore behavior.
