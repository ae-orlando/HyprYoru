# Yoru Cursor

Complete cursor theme generated from
[yorucur](https://github.com/ae-orlando/yorucur).

Cursor shapes, aliases, hotspots, and the `wait` / `progress` animations are
based on [Bibata Cursor](https://github.com/ful1e5/Bibata_Cursor)
(Bibata Modern Classic v2.0.7) by Abdulkaiz Khatri (ful1e5), recolored to the
Yoru teal-to-blue gradient. Bibata is licensed under GPL-3.0-or-later; see
`LICENSE`. The recolored artwork is distributed under the same license.

The pointer (`left_ptr`, plus aliases `default`, `arrow`, and
`top_left_arrow`) uses the Hyprland logo PNGs from
[hyprcow/hyprland_theme](https://github.com/hyprcow/hyprland_theme) by
JBluemchen80, MIT licensed; see `LICENSE.logo`.

Layout:

- `cursors/` - XCursor theme with 56 canonical shapes and 90 aliases at
  24, 32, 48, 64, and 96px, including `all-resize` (alias of `move`) for the
  Hyprland `cursor-shape-v1` protocol.
- `hyprcursors/` - HyprCursor build (`*.hlc`) compiled from the XCursor files.
- `manifest.hl`, `index.theme`, `cursor.theme` - theme metadata.

Rebuild from the yorucur repository with `python3 src/build.py`.
