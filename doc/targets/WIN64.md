# crustyBASIC on Windows x64

Use `@OPTION TARGET win64` for the Windows x64 executable target.
Output is a native `.exe`.

Portable runtime calls are documented in [`../API.md`](../API.md).
This page covers Windows x64 modes, options, formats, and runtime
notes. For command line target selection and dialects, see
[`../USAGE.md`](../USAGE.md).

## Systems

| System | Output | Notes |
| --- | --- | --- |
| `win64` | `.exe` | Native Windows x64 PE executable. |

NASM is the supported assembler. The target emits a PE executable
directly from NASM output.

## Basics

| Item | Value |
| --- | --- |
| CPU | x64 |
| Text | 80x25 |
| Code storage | RAM |
| Address size | 64 bit |
| String encoding | ASCII, with non ASCII bytes encoded as `?` |
| Newline byte | `$0D` |
| Integer math | Built in 16 bit integer support |
| `REAL` math | Native 64 bit IEEE 754 |
| Host OS | Win32 APIs are available |

All current Windows x64 programs use a 256 byte string buffer limit.

## Program Window

By default, `win64` builds a console subsystem executable. Text output
uses the console, and input reads console events.
`DISPLAY_MODE` starts as `CONSOLE`. `DISPLAY CONSOLE` returns output
to that console after a cell or bitmap mode.

When a console build also opens a GDI window, keyboard input follows the
focused window, and closing that window ends the program.

The GDI window shows `{program_title}` in its title bar. Use
`@OPTION PROGRAM_TITLE "Your Program Name"` to set a title of up to 255 bytes.

Press Alt+Enter in the GDI window to go full screen on the current
monitor. The picture stays centered and keeps its proportions. Press
Alt+Enter again to return to the previous window position.

In windowed mode, the display mode sets the window size. A window
uncovered while a frame is being drawn is repainted at the next `GFX_SWAP`
or `FRAME_WAIT`, so a partly drawn frame is never shown.

Console programs print into the console they were started from, so
their output stays in that window after they exit. When a console
executable is started by double clicking it, Windows closes the console
window as soon as the program exits; keep the program alive with input,
a wait, or a loop if its output should stay visible. GDI window builds
behave the same way: the window closes when the program returns.

Add this source option for a GUI subsystem executable with no console
window:

```basic
@OPTION WIN64_CONSOLE_WINDOW FALSE
```

| Option | Default | Effect |
| --- | --- | --- |
| `WIN64_CONSOLE_WINDOW` | `TRUE` | `FALSE` uses only the GDI window for text, graphics, and input. |
| `CRT_EFFECT` | `FALSE` | Start the GDI window with a CRT effect using `TRUE`, `MONO`, `GREEN` or `AMBER`. |

In UI window mode, `PRINT` text is drawn in the GDI window, `KEY` and
`INKEY_CODE` read window character input, and closing the window exits
the process on the next message pump or frame wait. In a bitmap mode,
`PRINT` draws its text into the bitmap, so it appears with the next
`GFX_SWAP` or `FRAME_WAIT`.
These builds start in `CELL` and `DISPLAY_HAS_MODE(CONSOLE)` returns `0`.

Console mode remains useful for text only programs and command line
tools. GDI programs that should not show a console window should set
`WIN64_CONSOLE_WINDOW FALSE`.

## Desktop Windows

`WINDOW_OPEN` opens windows on the Windows desktop, with up to eight
open at once, and calls `APP_INIT` automatically. Every window has a
title bar, so it can always be dragged and brought to the front.
`WINDOW_TEXT` uses the Windows system font.

`WINDOW_SCREEN_WIDTH`, `WINDOW_SCREEN_HEIGHT` and `WINDOW_SCREEN_TOP`
measure the desktop area outside the taskbar.

Pens 0 to 15 are white, black, red, green, blue, cyan, yellow, magenta,
light grey, dark grey, dark red, dark green, dark blue, dark cyan, dark
yellow and dark magenta. A new window draws with pen 1.

Arrow keys arrive as `KEY_UP`, `KEY_DOWN`, `KEY_LEFT` and `KEY_RIGHT`,
and function keys as `KEY_F1` to `KEY_F12`. Other keys give their typed
character.

`DISPLAY` and `PRINT` keep using the console or GDI window.

## Text And Cells

Console mode uses Win32 console APIs for output, clearing, positioning,
and keyboard events.

The console text grid follows the visible console window. `TEXT_WIDTH`,
`TEXT_HEIGHT`, `TEXT_COLUMNS`, `CLS`, and `POSITION` use the cached window
size and its position within the scrollback buffer. Resizing is applied when
the program next checks keyboard input. Ordinary printing does not query the
window size. Public dimensions cap at 255 cells because text coordinates are
U8; clearing and cursor tracking still use the full Windows dimensions.

With `--set optimize=speed`, console text is written a line at a time
and runs of cell changes are written together. A partial line or
pending cells appear at the next input, wait, `POSITION`, `COLOR`,
`CELL_FLUSH`, or `FRAME_WAIT`.

UI window mode draws text into the GDI window using 8x16 cells of a
fixed pitch font. `DISPLAY TEXT_80X25` selects the 80x25 text grid.
The cell calls draw into the same grid: `PRINT`
and `CLS` appear at once, while `CELL_FLUSH` (also `FRAME_WAIT` and
`GFX_SWAP`) shows pending cell changes. `COLOR`, `CELL_COLORS`, and
per-cell `CELL_COLOR` are available; cell attributes are not.

| Capability | Value |
| --- | --- |
| Text color | Yes |
| Cell color | Yes |
| Cell color size | 1x1 |
| Cell attributes | No |

## Graphics

Each bitmap mode has a 256 color palette. Entries 0 through 15 start
with the standard Windows colors. `GFX_BUFFERING` is `GFX_BUFFERING_COPY`,
so `GFX_SWAP` is `TRUE`.

The default graphics mode is `BITMAP_HIRES`.

`GFX_PRINT` and `GFX_PRINT_CENTER_X` use the included 8x8 font by default.
`CHARSET_COPY_DEFAULT` makes an editable copy with 256 entries of 8 bytes
each. Use `CHARSET_DEFINE` or `CHARSET_INSTALL_RANGE` to replace glyphs,
or `CHARSET_INSTALL` to copy all 2048 bytes. Uppercase and lowercase
letters have separate slots. `CHARSET_RESET` restores the included font.
Changes apply to new bitmap text. Console and cell text keep their usual fonts.

| Mode | Size | Colors | Notes |
| --- | --- | --- | --- |
| `CONSOLE` | Console window size | 16 | Host text output in console builds. |
| `CELL`, `TEXT_80X25` | 80x25 cells | 16 | Text display. |
| `BITMAP_HIRES`, `GDI_640X480` | 640x480 | 256 | Default bitmap mode. |
| `GDI_1024X768` | 1024x768 | 256 | Larger GDI bitmap mode. |
| `GDI_256X192_SCALE2` | 256x192 logical | 256 | Draws at 512x384 centered in a 640x480 window. |
| `GDI_320X200_SCALE2` | 320x200 logical | 256 | Draws at 640x400 centered in a 640x480 window. |
| `BITMAP_LORES` | not supported | | |
| `BITMAP_MULTICOLOR` | not supported | | |
| `CELL_MULTICOLOR` | not supported | | |

`DISPLAY_MIXED` opens the GDI window and directs cell output there in all
three bitmap modes. No source option is needed. It uses an 80x25 text
grid scaled to the bitmap, even when a console window is also open.
Text rows can start anywhere they fit; four rows are guaranteed at
starting rows 0 through 21.

Use `CELL_PRINT`, `CELL_COLOR`, and `CELL_COLORS` for the text region.
`CELL_CLS` clears only its selected rows. Text survives bitmap clearing,
frame updates, and window repainting. `DISPLAY` leaves mixed mode.
Ordinary `PRINT` keeps its usual output destination. Use
`WIN64_CONSOLE_WINDOW FALSE` to start without a console window. Closing
the GDI window ends the program.

Use `PALETTE_SET 42, RGB(255, 128, 0)` to turn color 42 orange or
`PALETTE_SET 42, RED` to copy the current red entry. Existing pixels
using that index change at the next refresh. `POINT` keeps returning
the index. `PALETTE_RESET` restores the default colors.

`COLOR_RGB(r, g, b)` sets the graphics foreground using channels from
0 through 255. It affects subsequent bitmap drawing, leaving existing
pixels, the background, and text colors unchanged. `GDI_COLOR` uses the
same operation. `GDI_FILL_RECT(x, y, w, h)` fills a rectangle with
the current GDI foreground color. Direct RGB pixels keep their color
when the palette changes.

`CLS`, `GDI_FILL_RECT`, and other drawing calls update the buffered
bitmap. `GFX_SWAP` publishes it immediately. `FRAME_WAIT` and blocking
input calls also publish pending changes, so portable programs do not
need a Windows-specific swap.

A typical bitmap frame loop is:

```basic
DO
	CLS
	PLOT 10, 10
	GFX_SWAP
	FRAME_WAIT
LOOP
```

## CRT monitor

Press Alt+C in the GDI window to toggle scanlines and phosphor glow.
Alt+M turns the effect on and cycles through color, white monochrome,
green and amber. Alt+C remembers the last choice.

Press Alt+P to preview a monitor setting. Highlight a choice to see it,
select it to keep it or press Escape to cancel. **Custom mono** opens
the Windows color picker.

The Apple II, Atari and CoCo settings give each horizontal pixel pair
one of four colors. Two dark dots give black and two lit dots give white.
A single lit dot gives the even or odd artifact color. Moving vertical
stripes one pixel sideways swaps the two colors. **Custom pair** lets
you pick the even color first and the odd color second. Alt+C toggles
scanlines and glow while keeping the artifact colors.

Use `@OPTION CRT_ARTIFACT ATARI800` to start with an artifact color pair.
Choose `APPLE2`, `APPLE2_BLUE`, `ATARI800`, `ATARI1200XL`, `ATARI800XL`,
`COCO` or `COCO_BLUE`. The default is `FALSE`. A pair replaces any
monochrome tint. Add `@OPTION CRT_EFFECT TRUE` for scanlines and glow.

## Scrolling

The default and `SCROLL_TYPE_SW` use pixel scrolling in every display
mode. Both axes have a granularity of one logical pixel. The two scaled
bitmap modes show each logical pixel as a 2x2 block in the window.
Bitmap scrolling preserves the full RGB pixel values.

Scrolling cells are 8x8 pixels in bitmap modes and 8x16 in text mode.
`SCROLL_MOVE` accepts positive or negative pixel amounts, one axis per
call, up to one cell width or height. `SCROLL_BEGIN` keeps the full view
and adds a hidden backing column or row for each enabled axis.
`SCROLL_BEGIN_REGION` selects a rectangle in scrolling cells; the area
outside it stays fixed. Mixed display text rows stay fixed over the bitmap.

Use `SCROLL_CELL_PUTC` and `SCROLL_CELL_COLUMN` to fill the backing
cells. The optional foreground color is a logical palette index;
without it, bitmap cells use the current RGB foreground.
Text cells keep their background colors. Movement and cell changes
appear together at `SCROLL_PRESENT`, which also waits for the next frame.

Starting text scrolling in a console build copies the visible console
characters and colors into an 80x25 GDI text window and selects `CELL`.
The window uses the same 8x16 cells as GUI builds. Larger console views
are cropped to 80x25; smaller views are padded with spaces.

`SCROLL_CLOSE` releases the backing buffer. Text mode resumes ordinary
cell rendering at the current cell boundary. Changing display mode also
closes scrolling.

## Images

Native image display supports:

| Format | Accepted files |
| --- | --- |
| `IMAGE_FMT_WIN64_INDEXED` | 256x192, one palette index byte per pixel. |

The converter accepts a 49152 byte raw index dump or PNG/PCX.
Converted images use RLE8 when it makes them smaller and otherwise keep
the original bitmap. `IMAGE_LOAD(path$)` reads a converted image file
from disk, packed or unpacked, and shows it in the 256x192 display.

Image effects support wipes and slides in all four directions, 16 step RGB
fades, and dissolves with 1, 2, 4, or 8 pixel blocks. They accept packed
and unpacked images. Dissolves use the 256x192 image display; fade out
works on any bitmap display.

## Sprites

The Windows x64 target uses software sprites drawn into the GDI
bitmap buffer.

| Feature | Value |
| --- | --- |
| Sprite count | Selected by `SPRITE_COUNT`, default 16 |
| Size | `w` by `h` pixels with sized `SPRITE_DATA`, or `w * 8` by `h * 8` pixels with `SPRITE_DATA_TILES` |
| Data bytes | `(w + 7) / 8` per row with sized `SPRITE_DATA`, 8 per tile otherwise; twice that in multicolor mode |
| X range | 0 through 632 |
| Y range | 0 through 472 |
| Collision | General sprite hit flag |
| Flip | `SPRITE_FLIP_X` and `SPRITE_FLIP_Y` |
| Expand | `SPRITE_EXPAND` doubles either axis |
| Priority | `SPRITE_PRIORITY` puts a sprite behind any background pixel that is not black |
| Multicolor | `SPRITE_MODE` with `SPRITE_MODE_MULTICOLOR`, 2 bits per pixel |
| Palettes | 8, set with `SPRITE_PALETTE_SET` and chosen with `SPRITE_PALETTE` |

Call `SPRITES_RESTORE` before changing the playfield beneath sprites.
This keeps old backgrounds from covering the new drawing.

After `SPRITES_ON`, `GFX_SWAP` draws pending sprites into the buffered
bitmap and shows the completed picture. `FRAME_WAIT` does not flush or
publish sprites.
`SPRITE_DATA_TILES` stores tiles left to right and then top to bottom.
`SPRITE_HIT_BG` counts any pixel under the sprite that is not black. It
checks the sprite's current shape and position and leaves the drawn
sprites in place.

The sized `SPRITE_DATA` form accepts `CONST` artwork written with
`% PIXELS` in multicolor mode. Use indices 0 to 3.
Multicolor data uses 2 bits per pixel, leftmost pixel in the high bits.
Code 0 is transparent and codes 1 to 3 draw palette colors `C0` to `C2`
of the sprite's palette. A palette color set with a color number draws
that color; the RGB form of `SPRITE_PALETTE_SET` draws the exact RGB
value. Unset palette colors draw white, light gray, and dark gray.

## Tile

The Windows x64 target uses the generic tile runtime.

| Capability | Value |
| --- | --- |
| Default backend | `TILE_BITMAP` |
| Native cells | Yes |
| Bitmap tiles | Yes |
| Tile colors | Yes |
| Tile kernels | No |
| Default wait | 1 frame |

The bitmap tile default display mode is `GDI_256X192_SCALE2`.
This gives tile programs a 256x192 logical surface using 8x8 bitmap
tiles, scaled to 512x384 and centered in a 640x480 GDI window.

## Input

`MOUSE_HIDE` and `MOUSE_SHOW` control the pointer over the graphics window.
`MOUSE_X`, `MOUSE_Y`, and `MOUSE_POSITION X, Y` use drawing surface pixels,
including the scale and offset of the displayed bitmap. Text windows use
client pixels; console mode uses desktop pixels. `MOUSE_STATE` and
`MOUSE_BUTTON(btn)` read the left, right, and middle buttons.

| Capability | Value |
| --- | --- |
| Keyboard | Yes |
| Individual held keys | Yes |
| Joystick ports | 2 |
| Buttons | 4 |
| Stick type | Windows (winmm) joystick, digital directions |
| Paddle axes | 0 |
| Mouse buttons | 3 |
| Keypad ports | 0 |
| Keypad `INPUT` | No |

In console mode, keyboard input reads Win32 console input events. When
standard input is redirected from a file or pipe, its bytes arrive as typed
characters, a CR LF pair reads as one CR, and a blocking `KEY` or `INPUT` ends
the program at the end of the input. In UI window mode, keyboard input comes
from the GDI window message loop.

`KEY_HELD` asks Windows whether a key is down without consuming input.
It reports keys only while the program's console or GDI window has the
focus.

`JOY` and `JOY_BUTTON` read a Windows joystick. `INPUT_JOY_KEYMAP` adds
keyboard keys of your choice as directions and a button.

## Sound

Win64 mixes eight voices numbered 0 through 7. Each voice has its own
volume from 0 to 15. `PLAY_NOTE` takes MIDI notes 36 through 95 and
continues until `SOUND_OFF` or `SILENCE`. `PLAY_NOTE_SHAPE` selects a
pulse, triangle, saw or noise waveform.

Use `@OPTION SOUND_CHIP SID6581` or `@OPTION SOUND_CHIP POKEY` to select
the sound for notes and beeps at startup. The default is `STANDARD`.

Press Alt+S in the GDI window to preview a sound. Select a choice
to keep it or press Escape to cancel.

| Sound | Effect |
| --- | --- |
| Standard | Sine tone by default, with all four waveform choices. |
| SID 6581 (C64) | Pulse tone by default, with envelopes and a shared filter for each group of three voices. |
| POKEY (Atari 800) | Tones use the closest available pitch. Noise uses the chip's noise sequence. |

Both chips use NTSC timing. WAV playback keeps its original sound.

`SOUND_PRESENT` reports whether Windows has a waveform output device.
`BEEP` and `PLAY_NOTE_FOR` durations and `DELAY` counts are in
milliseconds.

## Audio

Win64 plays prepared PCM WAV assets through `PlaySoundA` with the
memory, asynchronous, and no-default flags:

- `AUDIO_PLAYBACK_MODEL = AUDIO_PLAYBACK_AUTOMATIC` - Windows advances
  playback without frame service work.
- `AUDIO_FILE_SUPPORTED = TRUE` - `AUDIO_LOAD(path$)` preloads a prepared
  `.CBA` file into allocated memory and closes the file before
  returning.
- `AUDIO_TARGET_FILE_SUPPORTED = TRUE` - the path overload also accepts a
  plain RIFF/WAVE PCM file.
- `AUDIO_SOUND_SHARED = TRUE` - prepared audio and generated sound voices
  can play together.

Accepted WAV sources are `WAVE_FORMAT_PCM` with one or two channels and
8- or 16-bit samples. RIFX, RF64, IEEE float, `WAVE_FORMAT_EXTENSIBLE`,
and compressed codecs are rejected at conversion time. The CBA payload
is a canonical RIFF/WAVE image, so Windows consumes it directly. If the
waveform device rejects the prepared format at runtime, `AUDIO_PLAY`
returns `0` and the asset stays loaded and stopped.

## Timing

`FRAME_WAIT` publishes pending graphics, uses `QueryPerformanceCounter`
and `Sleep` to pace frames at about 60 Hz, and advances `FRAME_COUNTER`.
`TICKS` counts milliseconds and keeps running without `FRAME_WAIT`.
`TIMER_START` and `TIMER_STOP` store elapsed microseconds in
`TIMER_HI:TIMER_LO`.

| Capability | Value |
| --- | --- |
| `FRAME_SUPPORTED` | Yes |
| `TIMER_SUPPORTED` | Yes |
| `TICKS_HZ` | 1000 |
| `TICKS_FREE_RUNNING` | TRUE |

## System Commands

Windows x64 can run system commands and return their exit status.
`CMD_OPEN` captures standard output and standard error together. Use
`CMD_READ_LINE` to read the captured output, then `CMD_CLOSE` to finish
the command and get its exit status. Only one captured command can be
active at a time, and each line is limited by the destination string's
capacity.

| Capability | Value |
| --- | --- |
| `CMD_SUPPORTED` | Yes |
| `CMD_OUTPUT_SUPPORTED` | Yes |

## Command Line

`ARG` and `ARG_COUNT` read the Windows command line after the program
name. A backslash is an ordinary character, even before a double quote.
In QBasic listings, `COMMAND$` returns the arguments in uppercase,
separated by single spaces.

`ARG_PROGRAM` returns the program name as typed, such as `foobar` or
`foobar.exe`. Started from Explorer, it is the full path.

## Files And Net

File opens use the current drive by default. `FILE_DEVICE 0` selects A,
`FILE_DEVICE 1` selects B, `FILE_DEVICE 2` selects C, and so on. A drive
letter in the path takes precedence.

The file provider uses Win32 file handles. Read, write, append, update,
and directory modes are supported. Directory mode uses a `FindFirstFileA`
style listing, one name per line ending in CR LF. Paths longer than 259
characters fail to open with `FILE_UNSUPPORTED`. File channels run from 0
to 15. Opening a channel that is already open closes it first; if that
close fails, the new file is not opened and the close error stays in
`FILE_STATUS`.

The net provider uses Winsock sockets. `NET_CONNECT` accepts IPv4 and
IPv6 hosts and addresses. Socket handles, including listeners and
accepted clients, use channels 1 through 15, and the current net buffer
is 512 bytes. The window keeps running while a call waits for a name
lookup, a connection, room to send, or incoming data.

`NET_LISTEN` listens on IPv6 and IPv4 when the computer supports both.
`NET_ACCEPT` returns `0` at once when no client is waiting, so call it
from your main loop. `NET_GET_IP` returns the first IPv4 address of the
computer's host name, or its first IPv6 address when it has none.

An empty string sent with `NET_WRITE` on a UDP socket sends an empty
datagram. `NET_READ_COUNT` returns the bytes in the last read.
`NET_READ_STATUS` reports the result of the latest `NET_READ_REQUEST` or
`NET_WRITE`: `0` for success, `1` for a closed connection, `4` for a
datagram cut to the requested length, or `255` for an error.

## Error Handling

Win64 supports `ON_ERROR` with label, line number, numeric, and no-argument
`PROC` handlers. `ON_ERROR OFF`, `ERR()`, `RESUME`, and `RESUME_NEXT` are
also supported.

Console and UI text output failures and file open, close, read, and write
failures enter the active handler. Unsupported file operations do the same.
`ERR()` returns `FILE_UNSUPPORTED` (`255`) for these failures. End of file
remains the normal `FILE_EOF` status and does not enter the handler.
