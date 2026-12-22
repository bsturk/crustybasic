# Graphics assets

Editors can keep their own project files and export BASIC include files.
crustyBASIC also reads resource files directly, including CharPad projects,
PNG sheets, and native tilesets and maps. These paths use the same
graphics APIs; an editor does not need to manage source code or builds.

## Exported include files

Load an exported include with ordinary BASIC inclusion:

```basic
@INCLUDE "assets/terrain.cbi"
```

An exported include contains `CONST` values and arrays with explicit types.
Use `U8` for packed picture bytes, colors and byte indexes, and `U16` for
larger indexes, offsets and counts. Array bounds give the last index: an
eight byte picture uses `CONST PICTURE(7) AS U8`.

The compiler treats these as ordinary BASIC names. Existing exporters can
keep their names; the program refers to the names they produce. For new
exports, these suffixes match the resource import interface:

| Data | Information to export |
| --- | --- |
| Charset | `COUNT`, `WIDTH`, `HEIGHT`, `DATA`; `FIRST` when installing a range of character codes |
| Tileset | `COUNT`, `WIDTH`, `HEIGHT`, `BYTES_PER_TILE`, `BYTES_PER_PATTERN`, `DATA` |
| Tile colors | `PALETTE_BYTES_PER_TILE` and `PALETTE_DATA`, or a `COLORS` table for one color per picture |
| Map | `WIDTH`, `HEIGHT`, `COUNT`, `STRIDE`, `CELL_BITS`, `DATA` |
| Properties | Numeric tables such as `PROPERTIES`, `COLLISION`, `ROLE`, or `META_name`, in tile order |
| Markers | A count, position and kind tables, and constants naming the kinds |

Prefix the names with the asset name, such as `TERRAIN_DATA`. Picture width
and height are in pixels. Map width and height are in logical tiles. Map
cells run left to right, then top to bottom; `STRIDE` is stored bytes per
row and `CELL_BITS` is 8 or 4. Packed four bit maps store the left cell in
the high nibble and start each row on a byte boundary.

Keep native color numbers, palette selections and display mode information
with the pictures. Describe the packing in constants or a comment; native
layouts are described on the target pages. An include already contains
the exported bytes, so ordinary inclusion does not convert them for another
machine. A program can select a matching export for each target.

Maps and tile pictures must agree on tile IDs. Export a blank tile ID
explicitly when needed; zero has no special meaning to an ordinary include.
For metatiles built from character codes, keep their offsets and character
code table together. Keep collision and role values separate from colors,
and name their numeric meanings with constants.

Marker positions use logical tile coordinates. Separate screens or layers
can have separate named tables. Put any additional color or property tables
in a companion data include when the editor's export does not contain them.

Keep installation and drawing procedures in the program or a separate
helper include. This lets tools regenerate the data independently of the
code that uses it.

Keep an editor's export marker when replacing its generated data. For a
partial charset, record the first and last glyph numbers in the include so
the editor can reuse that range. A charset used as a table of pictures may
start at glyph zero even when the program installs it at another code.

## Direct resource imports

`@INCLUDE_CHARSET` and `@INCLUDE_CHARMAP` read character pictures and layouts.
`@INCLUDE_TILESET` and `@INCLUDE_TILEMAP` read logical tile pictures and maps.
Use the matching directive for a CharPad `.ctm` project; `AS charpad` selects
that reader explicitly. A project with the tile system enabled supplies
logical tiles, while a character map refers directly to character pictures.
The target pages describe the accepted modes and file versions.

crustyBASIC uses `.cbt` for tile artwork and `.cbm` for map layouts. Both are
UTF-8 JSON files containing data. Import them with `@INCLUDE_TILESET` and
`@INCLUDE_TILEMAP`; the compiler packs the artwork for the selected target.

The schemas `include/res/schema/tileset.schema.json` and
`include/res/schema/tilemap.schema.json` describe version 1.
The compiler also checks picture dimensions, references, palette limits,
and map sizes.

## Tilesets

```json
{
  "format": "crustybasic-tileset",
  "version": 1,
  "tile_width": 8,
  "tile_height": 8,
  "palette": ["#000000", "#ffffff"],
  "tiles": [
    {
      "id": "sand",
      "pixels": [
        [0, 1, 1, 1, 1, 1, 1, 0],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [1, 1, 1, 1, 1, 1, 1, 1],
        [0, 1, 1, 1, 1, 1, 1, 0]
      ],
      "metadata": {"collision": 1}
    }
  ]
}
```

- `tile_width` and `tile_height` apply to every tile, in multiples of 8
  from 8 through 248 pixels
- `palette` contains 1 through 256 RGB colors; index 0 is the shared backdrop
- `tiles` contains 1 through 256 pictures, in logical tile order
- `pixels` contains exactly `tile_height` rows of `tile_width` palette indexes
- `id` is a stable name, starting with a letter or underscore and containing
  letters, digits, underscores or hyphens

IDs are case sensitive in asset files. BASIC constants use uppercase names
with underscores, so IDs must also remain distinct after that conversion.
A tile named `sand` in an import called `TERRAIN` creates `TERRAIN_SAND`.
Maps refer to IDs rather than positions, so reordering pictures preserves
map references.

A tile may contain numeric `metadata`, such as collision, material, animation
or priority values. Each key produces an import table in tile order:
`TERRAIN_META_COLLISION`, for instance. Missing values are zero. Values range
from 0 through 65535; the generated table uses `U8` or `U16` as needed.

Root `metadata` holds other named numeric tables. Each table contains 1 through
65536 values. A root table and tile values must use different keys.

## Maps

```json
{
  "format": "crustybasic-tilemap",
  "version": 1,
  "tileset": "terrain.cbt",
  "width": 4,
  "height": 1,
  "cells": ["water", "sand", "sand", "water"],
  "markers": [{"id": "start", "x": 1, "y": 0, "kind": 1}]
}
```

`tileset` is relative to the map file and must name the tileset imported by
`USING`. Every cell names a tile in that file. `cells` is row major: left to
right, then top to bottom. Dimensions use logical tiles and may exceed 255;
the complete map contains at most 65535 cells.

Optional `encoding` selects `u8` (the default) or `packed4`. The latter stores
two assigned tile IDs per byte, left cell in the high nibble. Each row starts
a new byte; an odd final cell leaves the low nibble zero. Assigned IDs must
fit from 0 through 15. `LABEL_STRIDE` gives bytes per row and `LABEL_CELL_BITS`
gives 8 or 4. Read packed cells by extracting their nibble before drawing.

An optional `attributes` list supplies one byte per cell. Programs decide
what those bytes mean. Root `metadata` supplies additional numeric tables
using the same rules as tilesets.

Markers have unique IDs and zero based `x` and `y` positions within the map.
Their optional `kind` is a byte, defaulting to zero. Importing as `LEVEL`
creates `LEVEL_MARKER_COUNT`, constants such as `LEVEL_MARKER_START`, and
`LEVEL_MARKER_X`, `LEVEL_MARKER_Y`, and `LEVEL_MARKER_KIND` tables.

## Target overrides

Common artwork and metadata live at the root. Optional `targets` entries use
the target names accepted by `@OPTION TARGET`:

```json
{
  "targets": {
    "c64": {
      "palette": ["#000000", "#b8c76f"],
      "tiles": {
        "sand": {"metadata": {"priority": 1}}
      },
      "metadata": {"bank": [0]}
    }
  }
}
```

A tileset override can replace the palette, replace a named tile's pixels,
and add or replace metadata. Pixel overrides keep the common tile dimensions
and IDs. A replacement palette must contain every index used by the selected
pictures. Tile metadata merges by key; root metadata replaces a whole table
with the same key.

Map overrides can replace `attributes` and add or replace root metadata.
Tile IDs, map dimensions, cells, and markers remain common to every target.
Target metadata is exported as numeric tables; its meaning belongs to the
program or target library.

## Editor settings

Both formats accept optional `name`, `$schema`, and `editor` fields. Tiles
also accept `name` and `editor`; markers and target overrides accept `editor`.
Editors can keep arbitrary JSON under `editor`, such as zoom, brush settings,
selection, display names, or layer information. The compiler ignores it.

Files declare `format` and `version`. Editors should preserve fields they do
not change and keep the IDs of existing tiles and markers when editing them.
