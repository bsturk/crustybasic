# Web

Build a browser program with the standard compiler.

```sh
crustybasic build hello.cbs --set target=web
```

Open `hello.html` in a browser. The file includes the program, fonts and
packaged assets. It works offline and needs no separate assembler or server.

The browser tab shows `{program_title}`. Use `@OPTION PROGRAM_TITLE "Your Program Name"`
to set it yourself.

## Display

| `DISPLAY` mode | Size |
| --- | --- |
| `CELL`, `CELL_MULTICOLOR`, `CONSOLE` | 80 x 25 characters |
| `BITMAP_LORES`, `BITMAP_MULTICOLOR` | 320 x 200 pixels |
| `BITMAP_HIRES` | 640 x 480 pixels |
| `CANVAS_256X192` | 256 x 192 pixels |

Programs start in `CELL`. Use `DISPLAY_MIXED` to reserve text rows over a
bitmap. Each mode has 256 palette entries. Use `PALETTE_SET_RGB` to change
an entry or `COLOR_RGB` to select a drawing color directly.

`GFX_PRINT` and `GFX_PRINT_CENTER_X` use the active 8x8 charset.
Uppercase and lowercase letters have separate slots. Redraw bitmap text
after changing a glyph.

The display scales to fit its window and keeps its aspect ratio. Double click
or press Alt+Enter to toggle full screen when the browser permits it.
Alt+F also works in browsers that leave it free.

Press Alt+C to toggle the CRT effect. It adds scanlines and a faint
phosphor glow. Alt+M turns on the effect and cycles
through color, white monochrome, green and amber. Alt+C keeps your choice.

Press Alt+P to preview a monitor color. Choose a preset or click the swatch
beside **Custom mono** to pick your own color.

**Artifact color** gives each horizontal pixel pair one of four colors.
Two dark dots give black and two lit dots give white. A single lit dot
gives the **Even** or **Odd** color. Moving vertical stripes one pixel
sideways swaps the two colors.

Pick an Apple II, Atari or CoCo pair, or set **Even** and **Odd** yourself.
Press **Apply** to keep your settings or Escape to restore the previous ones.
Alt+C toggles scanlines and glow while keeping the artifact colors.

The effect starts off by default. Use `@OPTION CRT_EFFECT TRUE` for a color
CRT or replace `TRUE` with `MONO`, `GREEN` or `AMBER`.

Use `@OPTION CRT_ARTIFACT ATARI800` to start with an artifact color pair.
Choose `APPLE2`, `APPLE2_BLUE`, `ATARI800`, `ATARI1200XL`, `ATARI800XL`,
`COCO` or `COCO_BLUE`. The default is `FALSE`. A pair replaces any
monochrome tint. Add `@OPTION CRT_EFFECT TRUE` for scanlines and glow.

## Sprites

Use `SPRITE_MODE_MULTICOLOR` and `SPRITE_DATA ID, W, H, ADDR SHAPE`
with a `CONST` array written with `% PIXELS`. Each digit draws one pixel.
Zero is transparent. Values 1 to 3 select the three colors of the
sprite palette.

## Controls and sound

Click the display to give an embedded game keyboard focus. The arrow keys
also control joystick port 0. Space, X, Z and Enter act as its four buttons.
The mouse uses display coordinates. Two gamepads are available.

Programs start immediately. If the browser blocks sound, press a key or
click or tap the display to enable it. Use `@OPTION WEB_CLICK_TO_PLAY TRUE`
to show **Click to play** and wait before starting when sound is blocked.

Use `@OPTION SOUND_CHIP SID6581` or `@OPTION SOUND_CHIP POKEY` to select
the sound for notes and beeps at startup. The default is `STANDARD`.

Press Alt+S in a program that plays notes or beeps to preview **Standard**,
**SID 6581 (C64)** or **POKEY (Atari 800)**. Press **Apply** to keep the
sound or Escape to restore the previous choice.

All three choices play eight voices. SID uses a pulse tone by default.
POKEY uses the closest available pitch for each tone and a separate noise
shape. Both use NTSC timing. WAV playback keeps its original sound.

## Arguments

Supply one `arg` query parameter per argument in the page URL. `ARG_COUNT`
and `ARG` read them in order. `ARG_PROGRAM` returns the page filename.

## Files

`FILE_OPEN` reads packaged files and saves made by the program. Close a
writable file to save it in browser storage. Saves belong to the page address
and browser profile. Check `FILE_STATUS` after closing. Browser privacy
settings and storage limits can prevent a save from surviving a reload.

File errors enter an active `ON_ERROR` handler. `ERR()` returns the file
status. End of file leaves `FILE_EOF` in `FILE_STATUS` and continues normally.

## Networking

For `NET_CONNECT(NET_TCP, HOST$, PORT)`, supply the address of a binary
WebSocket bridge. The bridge forwards bytes to the TCP server. For a
server listening on local port 6508, run this command with websockify
installed.

```sh
websockify 127.0.0.1:6509 127.0.0.1:6508
```

Connect to `127.0.0.1` on port `6509`. Pages served over HTTPS use
`wss://` and need a secure bridge. Local HTML files use `ws://`.

## Publishing

On [itch.io](https://itch.io/docs/creators/html5), choose HTML for the
project type, upload the single HTML file and select the embedded player.
Choose an embed size with the same aspect ratio as the display to fill
the player.
