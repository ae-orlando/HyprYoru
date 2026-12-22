# GTK and Qt

GTK switches between `adw-gtk3-dark` and `adw-gtk3` with the Matugen mode.
Icons remain `kora-pgrey`, cursor `yoru_cursor_theme 24`, font `Adwaita Sans Medium 11`.

## Files

| Path                               | Purpose                                  |
| ---------------------------------- | ---------------------------------------- |
| `gtk-setting/gtk-3.0/settings.ini` | GTK3 theme/icon/cursor/font              |
| `gtk-setting/gtk-3.0/gtk.css`      | Imports `colors.css`, medium font weight |
| `gtk-setting/gtk-3.0/colors.css`   | Generated palette (matugen)              |
| `gtk-setting/gtk-3.0/bookmarks`    | Gitignored file-manager bookmarks        |
| `gtk-setting/gtk-4.0/settings.ini` | GTK4 theme/icon/cursor/font              |
| `gtk-setting/gtk-4.0/colors.css`   | Generated palette (matugen)              |
| `gtk-setting/gtk-4.0/gtk.css`      | Light adw-gtk3 widgets + Matugen overlay |
| cursors/yoru_cursor_theme          | Vendored full XCursor + HyprCursor theme |
| `gtk-setting/gtk-4.0/gtk-dark.css` | Dark adw-gtk3 widgets + Matugen overlay  |
| `qt6ct/qt6ct.conf`                 | Fusion style + `colors/matugen.conf`     |
| `qt6ct/colors/matugen.conf`        | Generated palette (matugen)              |
| `qt6ct/qss/`                       | Empty stylesheet dir                     |

## Live Settings

`install.sh` sets the chosen GTK preferences when defaults are enabled. An
explicit theme toggle syncs theme and color scheme after a successful palette
render; wallpaper-only changes leave GTK preferences alone. It never rewrites
the tracked `settings.ini` files.
For example, dark mode uses:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
gsettings set org.gnome.desktop.interface icon-theme 'kora-pgrey'
gsettings set org.gnome.desktop.interface cursor-theme 'yoru_cursor_theme'
gsettings set org.gnome.desktop.interface font-name 'Adwaita Sans Medium 11'
```

Hyprland also sets `QT_QPA_PLATFORMTHEME=qt6ct`, `XCURSOR_THEME=yoru_cursor_theme`,
and `XCURSOR_SIZE=24` in `hyprland/modules/env.lua`.
`install.sh` links `cursors/yoru_cursor_theme` to `~/.local/share/icons/yoru_cursor_theme`.
HyprCursor-aware apps use the compiled `hyprcursors/*.hlc` set; GTK and other
XCursor clients use `cursors/`. The theme is complete: 58 canonical shapes and
156 aliases (214 names) at 16/20/22/24/28/32/40/48/56/64/72/80/88/96px, covering
all Hyprland `cursor-shape-v1` names, including animated `wait` and `progress`,
plus compatibility aliases for legacy X11 and other popular cursor themes. The
pointer (`left_ptr`, `default`, `arrow`) is the Hyprland logo; the remaining
shapes, including Bibata's SVG-only `person` and `pin`, are Yoru-colored
versions of Bibata Modern Classic (GPL-3.0-or-later, see
`cursors/yoru_cursor_theme/LICENSE`). The theme is built from
[yorucur](https://github.com/ae-orlando/yorucur) with `python3 src/build.py`;
`cursors/yoru_cursor_theme/` holds the vendored build.
