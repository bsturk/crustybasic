# crustyBASIC on Dragon 32 and Dragon 64

Dragon 32 and Dragon 64 are a separate `dragon` target. They share the
6809, 6847 VDG, 6883 SAM, PIAs, screen layout, keyboard matrix, joystick
hardware, and DAC design used by the stock CoCo runtime, but use Dragon
BASIC ROM entry points and Dragon timing.

Select the default Dragon 32 with:

```basic
@OPTION TARGET dragon
```

Select an exact machine with `@OPTION SYSTEM`:

| System | Default output | ROM expected |
| --- | --- | --- |
| `dragon.32` | `.bin` | Dragon 32 BASIC |
| `dragon.64` | `.bin` | Dragon 64 32K mode BASIC |

`dragon.32` is the default. Both systems start at `$0E00`, keep code
and normal mutable data below the PMODE 4 screen, and return to BASIC
after `END`. The `.bin` is a load address binary that XRoar recognizes
and can run directly on a Dragon machine profile.

Select the model on the command line when building a loadable binary.

```text
crustybasic build hello.cbs --set system=dragon.32 -o hello.bin
```

Select an 8K or 16K automatic start cartridge with `OUTPUT_TYPE cart`:

```text
crustybasic build hello.cbs \
  --set output-type=cart -o hello.rom
```

The cartridge maps at `$C000`. `END` stops in a stable loop because an
automatic start cartridge has no BASIC return address.

### Dragon runtime support

The following stock hardware surfaces are implemented:

| Area | Support |
| --- | --- |
| Text and cells | 32x16 VDG text, cursor positioning, direct cell access, inverse text |
| Graphics | All stock VDG modes with plot, point, line, box, fill, and circle |
| Images | Embedded CoCo PMODE 4 images, including RLE8 data |
| Tiles | Cell and 8x8 PMODE 4 bitmap tiles |
| Sprites | One bit PMODE 4 software sprites and page flipping |
| Keyboard | Typed input, raw key input, and held key matrix polling |
| Joysticks | Two analog sticks, four paddle axes, and one button per port |
| Timing | Direct VSYNC frame wait, frame callbacks, `TICKS`, and `TIMER` |
| Sound | One blocking square wave voice and direct 6 bit DAC output |
| `REAL` | Dragon BASIC ROM arithmetic, conversion, power, and trigonometry |

The stock PAL systems use 50 Hz for `FRAME_HZ` and `TICKS_HZ`. Select
`@OPTION REGION REGION_NTSC` for 60 Hz. `TICKS` wraps after 65536 ticks.
`FRAME_WAIT` polls the PIA VSYNC flag directly. A callback registered
with `FRAME_INSTALL` runs when the program calls `FRAME_WAIT`.

Dragon BASIC uses different ROM addresses from Color BASIC. The Dragon
target has its own ROM call table for numeric input and output,
arithmetic, `SIN`, `COS`, `ATN`, `LOG`, `SQR`, `EXP`, and powers. The
screen output and keyboard trampolines use the documented Dragon RAM
workspace and indirect ROM vectors.

### DragonDOS BASIC listings

Select `@OPTION DIALECT dragondos` in the source, or build a text listing
with the dialect on the command line.

```sh
crustybasic build hello.bas --set dialect=dragondos
```

The dialect defaults to Dragon 32. Add `--set system=dragon.64` for
Dragon 64. Use a DragonDOS cartridge and a formatted disk. Listings use
Extended Color BASIC syntax for graphics, sound, joysticks, and numeric
`USR` calls.

| Disk statement | Use |
| --- | --- |
| `FWRITE "NAME";A$` | Append a record. DragonDOS creates the file if needed. |
| `FREAD "NAME";A$,B$` | Read successive fields. A comma separates fields. |
| `FLREAD "NAME";A$` | Read a whole line, including commas. |
| `CREATE "NAME",N` | Create a file of N bytes. |
| `CLOSE` or `CLOSE 1` | Close files on all drives or one drive. |
| `DIR`, `DRIVE 1`, `KILL "NAME.DAT"` | List files, select a drive, or delete a file. |

Place `FROM offset` and `FOR length` after the filename and before the
semicolon, as in `FWRITE "NAME",FROM 20,FOR 10;A$`. Offsets start at
zero. Each open file keeps its own read position. `LOC "NAME"` returns
that position, `LOF "NAME"` returns the length in bytes, and
`EOF("NAME")` returns 1 at the end of the file.

### Disk files

On either Dragon, use a DragonDOS controller and a formatted disk with
a RAM loaded program in the normal BASIC memory map.
`FILE_OPEN` accepts channels 1 through 10 and the read, write, append,
and update modes. Close each channel with `FILE_CLOSE` to flush it to disk.

Names use up to eight characters plus a three character extension.
Names use the current DragonDOS drive by default. `FILE_DEVICE` selects
drive 1 to 4. `FILE_DEVICE 0` returns to the current DragonDOS drive.
A drive in the name, such as `"1:SCORES.DAT"`, takes precedence.
The default extension is `.DAT`.
`FILE_MODE_WRITE` replaces an existing file and DragonDOS keeps the
previous contents in a sibling `.BAK` file. DragonDOS 1.0 can need one
free channel for the backup when creating or replacing a file.

Use `FILE_READ_LINE` and `FILE_WRITE_LINE` for text, or `FILE_LOAD` and
`FILE_SAVE_BYTES` for binary data. `FILE_SEEK` takes a byte offset from
zero through the file length. An append starts at the end of the file.
`FILE_STATUS` reports `FILE_EOF` on a read past the last byte.
`FILE_OPEN_NATIVE` takes the file mode and a drive number from 1 to 4.
Drive 0 uses the drive in the path or the current drive.

### Dragon 64 RAM and ACIA

Dragon 64 starts in its Dragon 32 compatible memory map. Its extra RAM
is optional because exposing it hides BASIC and prevents a clean return.
Enable the upper RAM data region with:

```basic
@OPTION SYSTEM dragon.64
@OPTION MEMORY_REGION upper_ram
```

This maps mutable data from `$7800` through `$FEFF`, masks IRQ and FIRQ,
and leaves code below the `$6000` PMODE 4 screen. `END` loops instead of
returning to BASIC. ROM keyboard input, `REAL` math, `TIMER`, and other
ROM or IRQ services must not be used in this mode. Direct hardware calls
such as `KEY_HELD`, graphics, joystick input, sound, and `FRAME_WAIT`
remain available. In this mode `TICKS` counts frames advanced by
`FRAME_WAIT` and `TICKS_FREE_RUNNING` is false.

The Dragon 64 ACIA is exposed through the `ACIA` chip namespace:

| Register | Address | Access |
| --- | --- | --- |
| `ACIA.DATA` | `$FF04` | read/write |
| `ACIA.STATUS` | `$FF05` | read only |
| `ACIA.COMMAND` | `$FF06` | read/write |
| `ACIA.CONTROL` | `$FF07` | read/write |

Dragon 32 does not expose this namespace. There is no portable serial
API yet, so Dragon 64 programs access the ACIA registers directly.

### References

Hardware details were checked against
[Dragon 32 Information for Machine Code Users](https://archive.worldofdragon.org/browse/downloads/Books/Dragon/Dragon%2032%20Information%20for%20Machine%20Code%20Users%20%28Dragon%20Data%20Ltd%29.pdf),
the [Dragon 32 Programmer's Reference Guide](https://archive.worldofdragon.org/browse/downloads/Books/Dragon-32-Programmers-Reference-Guide.pdf),
[An Introduction to DragonDOS](https://www.dragondata.co.uk/Publications/IntroDOS/index.html),
the [Dragon 64 Supplement](https://dragondata.co.uk/Publications/BASIC-MAN/DD_D64_Supplement.pdf),
and the [XRoar manual](https://www.6809.org.uk/xroar/doc/xroar.shtml).
