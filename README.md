```text
         .---------------------------.                           _        ____    _    ____ ___ ____
        /---------------------------/|       ___ _ __ _   _  ___| |_ _   | __ )  / \  / ___|_ _/ ___|
       /| _________________________ ||      / __| '__| | | |/ __| __| | ||  _ \ / _ \ \___ \| | |
      | | |                       | ||     | (__| |  | |_| |\__ \ |_| |_|| |_) / ___ \ ___) | | |___
      | | | 10 PRINT "CRUSTYBASIC"| ||      \___|_|   \__,_||___/\__|\__,|____/_/   \_\____/___|____|
      | | | 20 GOTO 10            | ||                                |___/
      | | | RUN                   | ||
      | | | _                     | ||
      | | |_______________________| ||
      | |  _           _        _   ||    .----------.
      | | |_|_________|_|______|_|__|/    | [======] |
      /_____________________________/     |    __    |
      |_____________________________|     |   |  |   |
        [_][_][_][_][_][_][_][_][_]       |___|__|___|
        [_][_][_][=======][_][_][_]

            \ )             ( /
             \ \__~^~^~^~__/ /
      _______-<   \ o   o /  >-_______
     ----------|    \___/   |----------
               \___________/
```

# crustyBASIC

crustyBASIC is a Rust based BASIC cross compiler for vintage
computers and video game consoles as well as modern systems. It compiles BASIC
source into native machine code that runs much faster than interpreted BASIC.
The compiler runs on Windows, macOS, and Linux.

Watch [An intro to crustyBASIC's features](https://www.youtube.com/watch?v=OD4shcmMcWg) on YouTube.

## Quick start

Download [crustyBASIC](#downloading-the-compiler). For native builds, also
download the [assembler for your target](#downloading-the-assembler).
The [web target](doc/targets/WEB.md) builds a single HTML file directly.

### Build for one target

Save this as `hello.cbs`. `@OPTION TARGET c64` selects the C64:

```basic
@OPTION TARGET c64

CLS
POSITION 0, 0
PRINT "HELLO, C64!"
```

Build the runnable program:

```bash
crustybasic hello.cbs
```

For the C64, this writes `hello.prg` beside `hello.cbs` and prints its
path. Use `-o` to choose a different path. You can also write the
command explicitly:

```bash
crustybasic build hello.cbs
```

To stop after generating assembly instead, use `compile`:

```bash
crustybasic compile hello.cbs -o hello.s
```

### Build for several targets

Replace the contents of `hello.cbs` with this portable version. Leave out
`@OPTION TARGET` so you can choose the target on the command line.

```basic
CLS
POSITION 0, 0
PRINT "HELLO, {target}"
```

The `--set target` option also sets the name in the greeting. For instance,
with `--set target=atari800`, the compiler replaces `{target}` with `atari800`.

```bash
crustybasic build hello.cbs --set target=c64       # writes hello.prg
crustybasic build hello.cbs --set target=atari800  # writes hello.xex
crustybasic build hello.cbs --set target=zx81      # writes hello.p
```

### Use target native features

This shows a Koala image and talks directly to the VIC-II and SID:

```basic
@OPTION TARGET c64
@INCLUDE_IMAGE TITLE "CRUSTY.KLA"

VIC.BORDER = BLACK
OK         = IMAGE_LOAD(ADDR TITLE_IMAGE)

SID.MASTER_VOLUME VOLUME_MAX
SID.ADSR 0, 0, 8, 12, 6
SID.FREQ 0, $116E
SID.CTRL 0, TRIANGLE + GATE
FRAME_DELAY 60
SID.GATE_OFF 0
```

## BASIC dialects and targets

**Write in a familiar BASIC dialect or use crustyBASIC's own syntax.**

Supported [dialects](doc/LANGUAGE.md#dialects) include Sinclair BASIC,
Commodore BASIC, Applesoft BASIC, Atari BASIC, QBasic, and more.
Select one with `@OPTION DIALECT`, such as `@OPTION DIALECT sinclair_basic`.
Dialect programs can use crustyBASIC's APIs and target other systems too,
such as QBasic on the C128, provided the program's features are available
on the target.

Write portable programs with shared graphics, sound, input, file, tile,
and sprite APIs, or build for a specific machine using its native display
modes, memory, hardware sprites, and chips such as SID, POKEY, and PSG.

Image and audio support includes both portable sources and native machine
formats. Assets can be embedded, converted, or loaded from storage.
See the [API reference](doc/API.md) and [target documentation](doc/targets/).

**Currently supported targets:**

- Amstrad
  - CPC 464 and compatibles
- Apple
  - ][+, //c, //e
- Atari
  - 400/800/XL/XE
  - 5200
  - 2600
  - 7800
  - 520/1040 ST
- Commodore
  - 64, 64 Ultimate
  - 128
  - Plus/4
  - VIC-20
  - Amiga 500, 600, 1200
- Dragon Data
  - Dragon 32 and Dragon 64
- Tandy/Radio Shack
  - CoCo 1, 2, 3
  - 1000 HX/SX/etc
- Miles Gordon Technology
  - SAM Coupe
- Nintendo
  - NES
- PC
  - MS-DOS 16 bit
  - IBM PCjr
  - Windows 64 bit (graphics and console)
  - Linux x64 (console)
  - Web assembly (WASM)
- Sinclair
  - ZX Spectrum 48K and 128K
  - ZX Spectrum Next
  - ZX81
  - Timex Sinclair 1000
- Many more to come!!

## Downloading the compiler

To download the latest compiled binaries, visit the **[Releases page](https://github.com/bsturk/crustybasic/releases)**.

## License

Please ask before redistributing crustyBASIC itself. See the [full license](LICENSE).

## Downloading the assembler

Building native programs requires the assembler for your target. The Atari ST uses
`vasmm68k_mot`, and the SAM Coupe uses `vasmz80_oldstyle`. Both go in the
release bundle's `tools/assemblers/vasm/<platform>/` folder. See the
[assembler downloads and platform folders](doc/USAGE.md#assemblers).

Check the license for each assembler you use, especially if you plan to sell your program.

## Screenshots

Screenshots are in the [screenshots](https://github.com/bsturk/crustybasic/tree/main/screenshots) folder.

## Community

- [Discord](https://discord.gg/c9Fd3KpjM) - join the discussions, get access to betas
- [itch.io](https://telengard.itch.io/crustybasic) - the main crustyBASIC page

## Submitting bugs

Please submit bug reports through [GitHub Issues](https://github.com/bsturk/crustybasic/issues) or on Discord.
Include the crustyBASIC version, your operating system, the target or system you
are building for, the command you ran, and any compiler or assembler output.

A small, self contained `.cbs` file that shows the problem is the easiest for me to reproduce.

## Learn more

- [**Usage guide**](doc/USAGE.md) - commands, targets, dialects, assemblers, and examples.
- [**Language reference**](doc/LANGUAGE.md) - core language syntax.
- [**API reference**](doc/API.md) - shared runtime calls, graphics, sound, input, and target capabilities.
- [**Target documentation**](doc/targets/) - native formats, display modes, chip APIs, and machine specific limits.
