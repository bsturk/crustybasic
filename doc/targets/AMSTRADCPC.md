# crustyBASIC on Amstrad CPC

Use `@OPTION TARGET amstradcpc` for the Amstrad CPC 464 class profile.
The system name is `amstradcpc.464`.

The default output is a `.dsk` disk image. Insert it in drive A and
type `RUN"DISC"` at the BASIC prompt. Emulators with disk autostart
can run `DISC.BAS` automatically.

Portable runtime calls are documented in [`../API.md`](../API.md).
This page covers CPC modes, firmware backed services, and current
limits.

## Basics

| Item | Value |
| --- | --- |
| CPU | Zilog Z80 |
| Output | `.dsk` disk image, optional `.bin` and `.raw` |
| Code start | `$4000` |
| Program RAM top | `$A67C` |
| Text grid | 40x25 in Mode 1 |
| Default screen | `$C000` |
| String encoding | ASCII |
| `REAL` | Fixed point Q16.16 |

The runtime uses CPC firmware calls first: text VDU, keyboard manager,
screen package, graphics VDU, and sound manager. Generated code,
mutable runtime storage, the heap, and the stack stay below `$A67C`
by default so AMSDOS, firmware RAM, and the screen stay intact.

## Text And Input

`PRINT`, `CLS`, `POSITION`, `CURSOR_HIDE`, and `CURSOR_SHOW` use the
firmware text VDU. `POSITION` takes zero based CrustyBASIC coordinates
and maps them to the firmware cursor coordinates. `TEXT_COLUMNS` returns the
active window width. Full screen widths are 20, 40, and 80 columns in
Modes 0, 1, and 2.

`GET`, `INKEY`, and raw key helpers use firmware keyboard polling. Text
input works through the shared Z80 input path. `JOY` and `JOY_BUTTON`
use the firmware joystick state and expose two digital ports with two
buttons per port.

Individual held keys = Yes. `KEY_HELD` asks CPC firmware whether a key
is down without consuming typed input.

## Graphics

Graphics coordinates follow the visible screen as text scrolls.

| CrustyBASIC mode | CPC mode | Size | Colors |
| --- | --- | --- | --- |
| `CELL` | Mode 1 text | 40x25 | text inks |
| `BITMAP_LORES` | Mode 0 | 160x200 | 16 |
| `BITMAP_HIRES` | Mode 1 | 320x200 | 4 |

`COLOR(fg, bg)` uses pen 0 for the background and erasing. In Mode 0,
each distinct standard foreground color has its own pen. Other foreground
colors share pen 15. Modes 1 and 2 start with pen 1 for the foreground.
`POINT` returns the pen number. Drawing skips pixels outside the screen.

In Mode 1, `TILE_BEGIN` enables three foreground pens and one shared
background (pen 0). The first three distinct foreground colors used by
`TILE_COLOR` when drawing tiles or by `COLOR` get pens 1, 2, and 3.
Further colors share pen 3. `TILE_CLS` or `CLS` frees the pens for new colors.

Building with `optimize = size` switches `PLOT`, `UNPLOT`, `POINT`, and
`LINE` to firmware absolute graphics calls, which take less code but
run much slower.

`GFX_CELL_BLIT` copies prepared cells straight to the screen. A cell is
eight rows, each 4 bytes in Mode 0, 2 bytes in Mode 1, and 1 byte in
Mode 2, in the pixel packing of that mode. Pens are part of the pixel
data, so each cell can use any pens the mode has.

Target specific constants:

| Name | Value |
| --- | --- |
| `MODE0` | `0` |
| `MODE1` | `1` |
| `MODE2` | `2` |

Target specific calls:

| Call | What it does |
| --- | --- |
| `GATEARRAY_MODE(mode)` | Set CPC screen mode. |
| `GATEARRAY_INK(pen, color)` | Set a firmware ink. |
| `TXT_PEN(pen)` | Select the text pen. |
| `TXT_PAPER(paper)` | Select the text paper. |
| `BORDER(color)` | Set the border color. |
| `PSG.TONE voice, period, volume, duration` | Queue a firmware sound block. |
| `PSG.QUEUE status, period, duration, volume, volenv, toneenv, noise` | Queue a full firmware sound block. |
| `PSG.ENV num, count, size, pause, ...` | Define a volume envelope, 1 to 5 sections. |
| `PSG.ENT num, count, size, pause, ...` | Define a tone envelope, negative num repeats. |
| `PSG.CHECK(channel)` | Read a channel's firmware sound status. |
| `PSG.RELEASE channels` | Release held sound channels. |

Color constants use CPC firmware palette IDs. Common names such as
`BLACK`, `WHITE`, `RED`, `CYAN`, `BLUE`, `YELLOW`, and `ORANGE` are
available through the target manifest.

## Chips

The target exposes CPC chip namespaces for hardware oriented code:

| Namespace | Contents |
| --- | --- |
| `GATEARRAY` | Gate Array port constant, mode constants, and aliases for mode, ink, and border helpers |
| `CRTC` | 6845 CRTC port constants |
| `PPI` | 8255 PPI port constants |
| `PSG` | AY voice count plus tone, queue, envelope, check, release, and all off helper aliases |

These namespaces expose constants and PROC aliases. CPC hardware is mostly
port I/O, so registers are reached through these helpers rather than
memory mapped writes.

## Sound

The portable sound API uses the CPC firmware sound manager and exposes
three voices. `PLAY_NOTE`, `PLAY_NOTE_SHAPE`, `PLAY_NOTE_FOR`,
`PLAY_NOTE_SHAPE_FOR`, and `BEEP` use portable notes. `PSG.SOUND voice,
period, waveform, volume` queues an exact CPC period, while `PSG.TONE`
also accepts a duration.

`PSG.QUEUE` fills the full firmware sound block: the status byte
carries channel, rendezvous, hold, and flush bits, and the block also
takes volume envelope, tone envelope, and noise period values.
Envelopes are defined with `PSG.ENV` and `PSG.ENT`. Firmware durations
are in 1/100 second units. If a channel queue is full, the queue call
waits for a free slot.

Timed sound scheduling is available on all three voices. The
`SOUND_TIMED_*` calls ride the free running firmware queue, so timed
notes advance without any per frame service call. `TICKS` reads the
300 Hz firmware clock and reports 50 Hz ticks.

## Files

AMSDOS uses the current drive by default. `FILE_DEVICE 0` selects A
and `FILE_DEVICE 1` selects B. A drive in the name takes precedence.

The portable file API uses the firmware cassette calls, which AMSDOS
takes over for disc, so the same program works from tape and disc.
With a disc interface, opening a file selects the disc however the
program was started. `FILE_MODE_READ` and `FILE_MODE_WRITE` are
supported. The firmware has one input and one output stream, so the
channel number, 0 to 9, only selects a status slot; two reads or two
writes cannot be open at once. `FILE_MODE_APPEND`, `FILE_MODE_UPDATE`,
`FILE_MODE_DIR`, and `FILE_COMMAND` are not supported. For
`FILE_OPEN_NATIVE`, AUX1 is the direction (1 read, 2 write) and AUX2
is unused. Text lines end with CR LF.

## Locomotive BASIC

Use `@OPTION DIALECT locomotive_basic` for a compatibility subset. The
dialect selects `amstradcpc.464` when no target or system is already
set.

Supported common statements include `MODE`, `LOCATE`, `INK` and
`BORDER` with flash colors, `PEN`, `PAPER`, `PLOT`, `PLOTR`, `MOVE`,
`MOVER`, `DRAW`, `DRAWR`, `ORIGIN`, `CLG`, `GRAPHICS PEN`,
`GRAPHICS PAPER`, `MASK`, `TEST`, `TESTR`, `XPOS`, `YPOS`, `CURSOR`,
`WHILE`/`WEND`, `SOUND` with up to seven arguments, `ENV`, `ENT`,
`RELEASE`, `RANDOMIZE`, `RND`, `TIME`, `INKEY(n)`, `CLEAR INPUT`,
`PRINT USING`, `DEC$`, `BIN$`, `STR$`, `UPPER$`, `LOWER$`, `SPACE$`,
`STRING$`, `SQ`, `FRAME`, `DEF FN`, `WINDOW`, `WINDOW SWAP`, `SYMBOL`,
`SYMBOL AFTER`, `TAG`, `TAGOFF`, `POS`, `VPOS`, `COPYCHR$`, `OPENIN`,
`OPENOUT`, `CLOSEIN`, `CLOSEOUT`, `CAT`, `EOF`, `EVERY`, `AFTER`, `REMAIN`,
`DI`, `EI`, `PRINT #9`, `WRITE #9`,
`INPUT #9`, `LINE INPUT #9`, `LINE INPUT`, `WRITE`, `OUT`, `INP`, `CLEAR`, `RUN`,
`ON ERROR GOTO`, `RESUME`, `ERR`, `DERR`, and `CALL &BB06`.

Graphics and palette statements call the CPC firmware as Locomotive
BASIC does. Coordinates are the 640x400 user units with the origin at
the bottom left, pens are pen numbers, and `MODE` leaves the palette
alone. `PLOT`, `PLOTR`, `MOVE`, `MOVER`, `DRAW`, and `DRAWR` take an
optional pen and drawing mode. `TIME` reads the 300 Hz firmware clock
as a `REAL`, which counts for about 7 hours.

`INPUT` prints `? ` after a prompt that ends in `;`, prints nothing
after a prompt that ends in `,`, and shows the cursor while typing. A `;`
right after `INPUT` or `LINE INPUT` leaves the cursor where Enter was pressed.
The parameter bytes of a control code printed with `CHR$`, such as `CHR$(31);CHR$(x);CHR$(y)`
to move the cursor, reach the firmware as they are, whatever their value.
`AND`, `OR`, and `XOR` are bitwise on signed 16 bit integers, and a
true comparison gives -1. `STR$` keeps the leading space of positive
numbers, and string literals keep their case.

`PRINT` prints a number with a space before it (a minus sign takes that
place) and a space after it, and a comma moves to the next print zone,
13 columns wide unless `ZONE` changes it. A zone that no longer fits in
the window starts a new line. Print items need no separator between
operands, so `PRINT F"Hz"` works.

`WINDOW #n,left,right,top,bottom` defines text window n, 0 to 7. A
`#n` after `PRINT`, `INPUT`, `CLS`, `LOCATE`, `PEN`, `PAPER`, `TAG`,
or `TAGOFF` aims that statement at window n, and `POS(#n)`,
`VPOS(#n)`, and `COPYCHR$(#n)` read window n. `PEN` takes a second
argument, 1 for transparent text. `TAG` prints text at the graphics
cursor until `TAGOFF`.

`DEF FNname(params)=expression` defines a function that can use the
program's variables and the arrays that have a fixed size. A `$` or `%` on
the name or a parameter makes it a string or an integer, and `FN name` and
`FNname` are the same function.

`ON ERROR GOTO line` sends a failed `OPENIN` or `OPENOUT` to the
handler with `ERR` set to 32 and `DERR` set to the disc error code,
and a `LINE INPUT #9` or `INPUT #9` with nothing left to read to the
handler with `ERR` set to 24. `EOF` is true as soon as the last data
has been read. `PRINT #9` writes numbers with their spaces and moves
to the next print zone and to `TAB` columns the way the screen does.
`RESUME` repeats the statement, `RESUME NEXT` goes on after it, and
`RESUME line` continues at a line. `ON ERROR GOTO 0` turns the handler
off, and `ERL` reads the number of the line the last error happened on.
An input file and an output file can be open at the same time.

`EVERY delay,timer GOSUB line` runs a subroutine each time `delay`
fiftieths of a second have passed and `AFTER delay,timer GOSUB line`
runs it once, on timer 0 to 3, with timer 0 when the number is left
out. `REMAIN(timer)` gives the time a timer had left and stops it.
`ON SQ(channel) GOSUB line` runs a subroutine once when the queue of the
sound channel 1, 2 or 4 has a free place, and runs again only after
another `ON SQ`.
A subroutine starts where the program loops: before each `NEXT` and
`WEND` and at a line that a `GOTO`, `GOSUB` or `IF` jumps back to, so
straight line code and a statement that waits, such as `INPUT`, finish
first. A timer of a higher number can interrupt the subroutine of a
lower one, `DI` holds the subroutines back and `EI` lets them run.

`SYMBOL n,row1,...,row8` redefines character n, with rows left out
taking the value 0, and `SYMBOL AFTER n` sets the first character that
can be redefined, 240 until changed.
`SYMBOL AFTER` takes 8 bytes of program memory for each character from
n up to 255.

Square brackets hold the subscripts of an array in place of parentheses,
so `A[1,2]` is `A(1,2)`. A string variable has room for the longest text
that the program gives it, up to 255 bytes.

`FIX`, `CINT`, `CREAL`, `UNT`, `LOG10`, `TAN`, and `MAX` and `MIN` with
up to four values work, and `HEX$` and `BIN$` take a width. `SPEED KEY`
sets the key repeat. `KEY n,text` sets the text a function key types,
and `KEY DEF number,repeat,normal,shift,control` sets whether a key
repeats and the codes it gives, with the codes left out unchanged.
`TRON`, `TROFF`, `WIDTH`, `MEMORY`, `ON BREAK`, `SPEED INK`,
`SPEED WRITE`, and `PRINT #8` (the printer) are accepted and do nothing.
`LIST` ends the program, a compiled program has no listing to print.
`FRE(0)` and `FRE("")` give the free bytes of working memory.

`FILL pen` fills the area around the graphics cursor with a pen, up to
the pixels of the graphics pen. `LOAD "name",address` reads a binary
file to an address, and `SAVE "name",B,start,length` writes one, with an
optional entry address after the length.

`CHAIN`, `CHAIN MERGE`, `MERGE`, `RUN` with a file name, and `LOAD` and
`SAVE` of a program print a message and end the program, and the
compiler warns about them.

`CALL address,args` and RSX commands such as `|DIR,"*.BIN"` pass their
arguments the way the machine does: `A` holds the count and `IX` points
at 16 bit values, the last argument first. `@name` is the address of a
variable, and `@name$` or a string argument is the address of a three
byte descriptor, a length and the address of the characters.

`CLEAR` sets every plain variable to 0 or empty, stops the timers, gives
up the open files without writing what is still buffered and turns the
`ON ERROR` handler off. `RUN` and `RUN line` do the same and start again.
Arrays that have a fixed size and hold numbers are set to 0 as well.

Tokenized Locomotive BASIC files load directly: a saved `.bas` file,
with or without its AMSDOS header, is detected and decoded to a
listing before compiling. `&` hex and `&X` binary literals and bare
word `DATA` items are handled.

`WHILE`/`WEND` works across lines and inline, for example
`WHILE I<5 : PRINT I : I=I+1 : WEND`. The `SOUND` status byte passes
channel, rendezvous, hold, and flush bits straight to the firmware.
`ENV` and `ENT` take 1 to 5 software sections; hardware envelope
sections are not supported. `MID$` assignment and string arrays work.

An array and a plain variable can share a name, and an array used
without `DIM` has 11 elements, 0 to 10, in each dimension. A dot can be
part of a name, as in `c.x`. A second `DIM` of an array after `ERASE`
clears it, and when its size comes from a value of the program that
value can change. Numbers are `REAL` like on the machine, a
name ending in `%` is a 16 bit integer, and `!` marks a `REAL`. Hex
numbers from `&8000` up are negative, like the machine's 16 bit
integers. `DEFINT A-Z` makes every plain name an integer, and `DEFSTR`
makes the plain names that begin with the letters it lists strings.
A `REAL` is a fixed point number with a whole part up to 8388607 and
a fraction in 256ths. It prints with up to 2 decimals, so a number
with 2 decimals reads back as it was typed. A name used only with
whole numbers runs as an integer. `/` and `^` always give a `REAL`,
`MOD` and `\` take integers, and a `REAL` that becomes an integer, in
an integer variable, an array index or an argument, rounds to the
nearest whole number with halves going away from zero. `@OPTION
BUILTIN_REAL Q16_16` brings back five decimals and a range of 32767.

## Assembler

The configured assembler is `vasmz80_oldstyle` through `vasm`. This
repository vendors a Linux `vasmz80_oldstyle` binary under
`tools/assemblers/vasm/linux-x86_64`. Other hosts may need to stage the
assembler before using `build`, or use `compile` to stop at assembly.

## Loading

The disk uses CPC data format with one side, 40 tracks and 9 sectors
of 512 bytes per track. `DISC.BAS` runs the AMSDOS binary by name.
Files added with `@INCLUDE_FILE` keep their 8.3 names on the disk.

For a standalone AMSDOS binary, select `--set output-type=bin` or
write a `.bin` file. Transfer it to tape or disk and use `RUN"NAME.BIN"`.
For a raw binary, select `--set output-type=raw` or write a `.raw` file.
Both load and start at `START_CODE` (`$4000` by default).
