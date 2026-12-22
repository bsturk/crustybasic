# CBM text escapes

C64, C128, VIC-20, and Plus/4 accept these names inside strings, in both
crustyBASIC and their BASIC dialects. Names ignore case; spaces, hyphens,
and underscores are interchangeable.

`{$NN}` or `{N}` inserts an exact byte. For instance, `{$5C}` inserts the
pound character. `{DOWN*4}` repeats a code four times. `{{` and `}}`
insert literal braces.

The screen editor interprets the bytes. Colors and display effects depend
on the machine. Target overrides are listed below.

## Common names

| Names | Bytes |
| --- | --- |
| `NUL`, `NULL` | `$00` |
| `CTRL-A` through `CTRL-Z` | `$01` through `$1A` |
| `STOP` | `$03` |
| `BELL`, `BEL` | `$07` |
| `DISH`, `ENSH` | `$08`, `$09` |
| `HTAB` | `$09` |
| `LF`, `LINE_FEED` | `$0A` |
| `RETURN`, `RET`, `ENTER`, `CR` | `$0D` |
| `LOWER`, `LOWERCASE`, `LOWER CASE`, `TEXT_LOWER`, `SWLC` | `$0E` |
| `DOWN` | `$11` |
| `RVS_ON`, `RVSON`, `RVON`, `REVERSE ON` | `$12` |
| `HOME` | `$13` |
| `DEL`, `DELETE` | `$14` |
| `ESC`, `ESCAPE` | `$1B` |
| `RIGHT`, `RGHT` | `$1D` |
| `SPACE`, `SPC` | `$20` |
| `TAB` | Four spaces |
| `POUND`, `UP_ARROW`, `LEFT_ARROW` | `$5C`, `$5E`, `$5F` |
| `RUN`, `SHIFT_STOP` | `$83` |
| `F1`, `F3`, `F5`, `F7` | `$85`, `$86`, `$87`, `$88` |
| `F2`, `F4`, `F6`, `F8` | `$89`, `$8A`, `$8B`, `$8C` |
| `SRET`, `SHIFT RETURN` | `$8D` |
| `UPPER`, `UPPERCASE`, `UPPER CASE`, `TEXT_UPPER`, `GRAPHICS`, `SWUC` | `$8E` |
| `UP` | `$91` |
| `RVS_OFF`, `RVSOFF`, `RVOF`, `REVERSE OFF` | `$92` |
| `CLR`, `CLEAR` | `$93` |
| `INST`, `INSERT` | `$94` |
| `LEFT` | `$9D` |
| `SHIFT SPACE` | `$A0` |
| `PI` | `$FF` |

`SHIFT-A` through `SHIFT-Z` insert `$C1` through `$DA`. `CBM-A`
through `CBM-Z` insert the corresponding Commodore key graphics.
The graphic key names also include `CBM-@`, `CBM-+`, `CBM--`,
`CBM-*`, `CBM-^`, `CBM-POUND`, `SHIFT-@`, `SHIFT-+`, `SHIFT--`,
`SHIFT-*`, `SHIFT-^`, and `SHIFT-POUND`.

## Color names

| Names | Byte |
| --- | --- |
| `BLACK`, `BLK` | `$90` |
| `WHITE`, `WHT` | `$05` |
| `RED` | `$1C` |
| `CYAN`, `CYN` | `$9F` |
| `PURPLE`, `PUR` | `$9C` |
| `GREEN`, `GRN` | `$1E` |
| `BLUE`, `BLU` | `$1F` |
| `YELLOW`, `YEL` | `$9E` |
| `ORANGE`, `ORNG` | `$81` |
| `BROWN`, `BRN` | `$95` |
| `LIGHT RED`, `PINK`, `LRED` | `$96` |
| `DARK GRAY`, `DARK GREY`, `GRY1`, `GRAY1`, `GREY1`, `GRAY 1`, `GREY 1` | `$97` |
| `GRAY`, `GREY`, `MIDDLE GRAY`, `MIDDLE GREY`, `GRY2`, `GRAY2`, `GREY2`, `GRAY 2`, `GREY 2` | `$98` |
| `LIGHT GREEN`, `LGRN` | `$99` |
| `LIGHT BLUE`, `LBLU` | `$9A` |
| `LIGHT GRAY`, `LIGHT GREY`, `GRY3`, `GRAY3`, `GREY3`, `GRAY 3`, `GREY 3` | `$9B` |

VICE listing spellings such as `LT.RED`, `LT.BLUE`, `LT GREEN`,
`LIG.RED`, `LIG.GREEN`, and `LIG.BLUE` also work.

## Target additions and overrides

| Target | Names and bytes |
| --- | --- |
| Plus/4 | `PINK` `$97`; `BLGN`, `BLUE_GREEN` `$98`; `LBLU` `$99`; `BLU` `$9A`; `LGRN` `$9B`; `DBLU`, `DARK_BLUE` `$1F` |
| Plus/4 | `FLASH_ON`, `FLON` `$82`; `FLASH_OFF`, `FLOF` `$84`; `HELP` `$8C` |
| C128 | `UNDERLINE_ON` `$02`; `UNDERLINE_OFF` `$82`; `FLASH_ON` `$0F`; `FLASH_OFF` `$8F`; `HELP` `$84` |
| C128 | `CHARSET_LOCK` `$0B`; `CHARSET_UNLOCK` `$0C`; `TAB_SET_CLEAR` `$18`; `SHIFT_TAB` `$1A` |
