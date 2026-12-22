# The tenliner dialect

Use `tenliner` to shorten numbered crustyBASIC listings with compact
statements and game API calls. The [converter](#convert-a-listing)
can shorten an existing listing.

## Compile a listing

Choose the target and dialect outside the listing to save space.

```bash
crustybasic compile game.bas --set target=zxspectrum --set dialect=tenliner -o game.s
```

You can also put the settings in `game.config.toml` beside `game.bas`.

```toml
target = "zxspectrum"
dialect = "tenliner"
```

## Write a listing

Use line numbers 0 through 9 for ten lines. The first statement can
touch the number. Separate statements with `:`. Full spellings work
alongside shortcuts. Bare numeric names use the target's default type,
usually `U8` on 8 bit machines. Set starting values in the listing.
A final string can end at the line break.

Put `@I"file.cbi"` on its own line before the numbered program to
include declarations. It has the same meaning as `@INCLUDE "file.cbi"`.

## Statements and control flow

| Write | Meaning |
| --- | --- |
| `>3`, `<8`, `<`, `.` | `GOTO 3`, `GOSUB 8`, `RETURN`, `END` |
| `!X=0,4` | `IF X=0 THEN GOTO 4` |
| `!X<9,+X:>2` | `IF X<9 THEN X=X+1:GOTO 2`. Both statements are conditional. |
| `^I,9`, `^I,2,9`, `^I,2,9,2` | `FOR I=0 TO 9`, `FOR I=2 TO 9`, `FOR I=2 TO 9 STEP 2` |
| `^` | `NEXT` |
| `+X`, `-X`, `X+=N`, `X-=N` | Add or subtract one or `N` from a numeric scalar. |
| `?X`, `#X` | `PRINT X`, `INPUT X` |
| `D.2,3`, `R.X,Y`, `RS.`, `RS.8` | `DATA 2,3`, `READ X,Y`, `RESTORE`, `RESTORE 8` |
| `W.A,V`, `P(A)` | `POKE A,V`, `PEEK(A)` |

## Game API shortcuts

Game calls take the usual [API](API.md) arguments on targets that
provide them. Keep the dot in names like `P.` so the arguments can
follow immediately.

| Write | Meaning |
| --- | --- |
| `*`, `C.1,0` | `CLS`, `COLOR 1,0` |
| `&X,Y`, `&X,Y,"*";` | `POSITION X,Y`, `POSITION X,Y:PRINT "*";` |
| `T.X,Y,A$`, `U.X,Y,C`, `G(X,Y)` | `CELL_PRINT`, `CELL_PUTC`, `CELL_GETC` |
| `TW`, `TH` | `TEXT_WIDTH`, `TEXT_HEIGHT` |
| `M.1`, `P.X,Y`, `L.X,Y,U,V`, `O.X,Y,N` | `DISPLAY`, `PLOT`, `LINE`, `CIRCLE` |
| `S.I,X,Y`, `S+I`, `S-I`, `SH I` | `SPRITE_MOVE_TO`, `SPRITE_SHOW`, `SPRITE_HIDE`, `SPRITE_HIT` |
| `B.2`, `/`, `~`, `~3` | `BEEP 2`, `GFX_SWAP`, `FRAME_WAIT`, `FRAME_WAIT 3` |
| `IK`, `RK`, `KH 79` | `INKEY_CODE`, `RAWKEY_CODE`, `KEY_HELD 79` |
| `J 0`, `JB(0,0)`, `R 10` | `JOY 0`, `JOY_BUTTON(0,0)`, `RAND 10` |

For `J`, `P` and `R`, omit parentheses around a decimal integer.
Use `R(N)` or `R(N+1)` for a variable or expression. Single letters
remain available as scalars. Reserve the two letter names in the
table and the call forms `G(X,Y)`, `J(N)`, `P(N)` and `R(N)`.

## Convert a listing

Use Python 3.11 or later to convert crustyBASIC source.

```bash
python3 tools/cb-tenliner.py game.cbs -o short.cbs
crustybasic compile short.cbs --set dialect=tenliner --set target=zxspectrum -o game.s
```

The converter abbreviates statements and game calls, removes comments,
numbers direct branch destinations and packs statements into at most
ten lines. It counts line numbers, spaces and leading `@I"file.cbi"`
includes. Keep relative include paths valid from the output directory.
Use `--width 256` to change the default of 120 characters per line.
Without `-o`, the listing goes to standard output. Counts and any
`--set` options taken from the source go to standard error. Put any
reported TOML entries in `short.config.toml` or a [folder config](USAGE.md#folder-config).
Move settings that require source into a separate file and pass it
with `--include`. Put any `@IF` checks that depend on those settings
after them in the same file. Check the reported `@REQUIRES` conditions
when choosing a target. The converter leaves these checks out of the
listing.

Use a single listing or a `PROC MAIN` with direct jumps to labels or
line numbers. Write block keywords on separate lines. Check the
result on the intended target.

## Contest limits

The [2026 contest rules](https://gkanold.wixsite.com/homeputerium/rules-2026)
allow abbreviations and compiled BASIC with visible source. PUR-80
requires a factory BASIC. For PUR-120 or EXTREME-256, check each
logical line against 120 or 256 characters. Keep the listing and
the counts with your entry. For ASCII source with one numbered line
per row, this prints each length including spaces and line numbers
and returns an error if the listing exceeds either limit.

```sh
awk -v max=120 '{sub(/\r$/,""); print length, $0; if(length>max) over=1} END{exit (NR>10 || over)}' game.bas
```
