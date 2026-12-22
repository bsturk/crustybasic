# crustyBASIC on Linux x64

Use `@OPTION TARGET linux64` for the native Linux x64 executable target.
The default output extension is `.elf`.

Portable runtime calls are documented in [`../API.md`](../API.md).
For command line target selection, see [`../USAGE.md`](../USAGE.md).

## Build Requirements

`crustybasic build` uses NASM:

```bash
crustybasic build hello.cbs
```

No Linux compiler or linker is needed. A suitable NASM build can produce
the executable from Linux, Windows, or macOS.

The executable dynamically loads glibc, libm, and libdl when it runs.
Builds made on x64 Linux use that system's glibc loader path. Builds made
on other hosts use the standard `/lib64/ld-linux-x86-64.so.2` path. A
build does not inherit the build host's glibc version requirement. A file
moved from Windows may need its executable permission set on Linux.

Sound and prepared WAV playback load SDL2 at runtime. Programs can still
build and run without SDL2 when they do not use sound or audio.

## Basics

| Item | Value |
| --- | --- |
| CPU | x64 |
| Text | 80x25 default, `TEXT_COLUMNS` follows the terminal width |
| Code storage | RAM |
| Address size | 64 bit |
| String encoding | ASCII |
| Newline byte | `$0A` |
| Integer math | Built in 16 bit integer support |
| `REAL` math | Native 64 bit IEEE 754 |
| Host OS | Linux services are available |

## Terminal

`PRINT`, `CLS`, `POSITION`, `COLOR`, `CURSOR_HIDE`, and
`CURSOR_SHOW` use the terminal. Keyboard input uses raw terminal input.
`COLOR fg, bg` selects foreground and background colors from the terminal's
16 color palette.
The original input mode and visible cursor are restored when the program
exits normally or receives Ctrl C, SIGTERM, SIGHUP, or SIGQUIT. Input mode
is restored while suspended and reapplied on resume. A blocking key read
ends the program when its input stream closes.

`RAWKEY` and `RAWKEY_CODE` read typed characters, like `INKEY` and
`INKEY_CODE`. They do not report whether a key is held or released,
including over SSH. `KEY_HELD_SUPPORTED` is false.

`COLOR_RGB` accepts red, green, and blue values from 0 through 255
and selects the nearest fixed xterm-256 color cube or grayscale entry.

`TEXT_WIDTH` and `TEXT_HEIGHT` are the 80x25 defaults. `TEXT_COLUMNS` gives
the current terminal width when stdout is a terminal.

## Files

The portable file API supports read, write, append, update, and directory
modes on channels 0 to 15, and all 16 can be open at once. Directory mode returns one entry per line, and one
directory listing can be open at a time.

## Networking

The portable net API supports TCP and UDP client connections. Socket
handles use channels 1 through 15, and the current read buffer is 512
bytes. Server calls are not available.

## System Commands

Linux supports all portable system command calls:

| Call | Purpose |
| --- | --- |
| `CMD` | Run a command and return its exit status |
| `CMD_OPEN` | Run a command and capture its output |
| `CMD_READ_LINE` | Read one captured line |
| `CMD_CLOSE` | Finish the command and return its exit status |

Only one captured command can be active at a time.

## Command Line

`ARG` and `ARG_COUNT` return the arguments as the shell passed them, so
the shell's own quoting rules apply. Arguments beyond the first 4096
bytes of the command line are not seen.

`ARG_PROGRAM` returns the program as the shell ran it, such as
`./foobar`.

## Timing

`DELAY` uses milliseconds. `FRAME_WAIT` paces at about 60 Hz.
`TICKS` uses a 1000 Hz monotonic counter. `TIMER_START` and `TIMER_STOP`
store elapsed microseconds in `TIMER_HI:TIMER_LO`.

## Sound And Audio

The portable sound API provides four square wave voices through SDL2.
Voices continue until stopped, including during input and commands.
Prepared audio accepts PCM WAV data from an embedded CBA asset or a file.
Playback advances automatically. `SOUND_PRESENT` reports whether SDL2
audio output is available.

If SDL2 reports zero playback devices, the program runs silently for the
rest of the session and `SOUND_PRESENT` returns 0.

To force silent playback, select SDL2's dummy driver.

```sh
SDL_AUDIODRIVER=dummy ./your-program.elf
```

To use silent audio for all programs launched from the current shell:

```sh
export SDL_AUDIODRIVER=dummy
```

## Visual APIs

Bitmap graphics, images, sprites, and tiles are not provided. Terminal
text and terminal colors are available.
