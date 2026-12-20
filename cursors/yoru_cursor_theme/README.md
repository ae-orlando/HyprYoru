# Yoru Cursor

Vendored from [hyprcow/hyprland_theme](https://github.com/hyprcow/hyprland_theme) at commit `9529c54`, MIT licensed (see `LICENSE`).

Layout:

- `cursors/` - XCursor theme for GTK, XWayland, and other XCursor clients.
- `hyprcursors/` - HyprCursor theme for hyprland and hyprcursor-aware apps.
- `hyprcursors/yoru_cursor_theme.hlc` was rbult from the XCursor file so it
  contains all five source sizes (24-96px) and the original hotspot.

> Rebuild the HyprCursor file after changing the XCursor source.
> From `cursors/yoru_cursor_theme` directory:

```bash
hyprcursor-util --extract . -o /tmp/hyprcursor-build
cat > /tmp/hypcursor-build/extracted_yoru_cursor_theme/manifest.hl <<'EOF'
name = Yoru Cursor
description = Hyprland logo cursor theme (xCursor + Hyprcursor)
version 0.<x> # Where `x` is the version number.
cursors_directory = hyprcursors
EOF
hyprcursor-util --create /tmp/hyprcursor-build/extracted_yoru_cursor_theme \
-o "/tmp/hyprcursor-build/compiled/theme_Yoru Cursor/manifest.hl" manifest.hl
```

> [!IMPORTANT]
> _**The theme is linked to `~/.local/share/icons/yoru_cursor_theme`** by `instal.sh`_

