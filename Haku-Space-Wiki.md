# Haku Space Wiki

After install.sh and first boot into hyprland, you should run script `updatetheme` (type `updatetheme` in terminal) to update font and color for Haku Space if they aren't synchronize.

## 1) ⚙️ Hyprland Configuration
- Path: `~/.config/hypr`
- Main configs: `hyprland.lua` and `keybinding.lua`.

---

## 2) 🎨 Theme State Injection (Wallpaper → Accent/Font → 5 apps)
- A single generator `~/.local/bin/gen-style.sh` writes theme *state files* to `~/.local/state/haku_theme/` (defaults: `ACCENT_COLOR=#ffffff`, `FONT_FAMILY`, `FONT_SIZE`).
- State outputs: `colors.css` + `fonts.css` (GTK CSS), `rofi-style.rasi` (Rofi), `hyprland-style.conf` (Hyprland/Hyprlock via `source`), `kitty-style.conf` (Kitty via `include`).
- Apps consume state (static config only): Waybar/Swaync `@import` CSS + use `@accent_color`; Rofi `@import` rasi; Hyprland/Hyprlock `source` + use `$font_family`; Kitty `include` state.
- Wallpaper picker (`wallselect`) extracts an accent color from the selected wallpaper and runs `ACCENT_COLOR="$ACCENT" gen-style.sh`.
- `~/.local/bin/apply-style.sh` applies GTK font via `gsettings` (best-effort) and reloads/restarts: `hyprctl reload`, Waybar, Swaync, Kitty (`kitty @ load-config`).
- `changetheme` (Rofi UI) changes only font/size: reads current accent from state, calls `gen-style.sh "$ACCENT" "$FONT" "$SIZE"` then `apply-style.sh`.
---

## 3) 📍 Asset Locations
- Icons: `~/.icons`
- Themes: `~/.themes`
- User scripts: `~/.local/bin`
- Fastfetch logos: `~/Documents`
- Wallpapers: `~/Pictures/Wallpapers`
- Lively wallpapers: `~/Videos/Wallpapers`
- Lively wallpaper thumbnail: in folder Preview `~/Videos/Wallpapers/Preview` and add image .jpg/.png (same name with video) to appear thumbnail in rofi select menu if you want to use lively wallpaper

---

## 4) 🌈 Waybar Tweaks & Controls
- Setup: To enable the Clock module, open the Waybar config file and set your custom timezone and locale.
- Audio & Brightness: Scroll to adjust volume/brightness levels.
- Brightness Module: Left-click to toggle hyprsunset ON, right-click to turn it OFF.
- Volume Module: Left-click to Mute/Unmute, right-click to launch pavucontrol.
- Clock Module: Click to open the Haku Menu.

---

## 5) 📒 Customizing Haku Menu Options
- Open the menu (SUPER + TAB), go to tab `Setting` and choose option `Haku Menu Setting`
- To customize the options in Haku Menu, check the script that matches each tab (for example, the `General` tab is handled by `~/.local/bin/hm-general`).
- You can add or remove menu items here. Just follow the pattern I used in the file.
- Need script: `hakumenu` (main), `hm-general`, `hm-theme`, `hm-setting`.

---

## 6) 🌠 Workspace 1: The Idle Screen & Hidden Features Haku Space
- Open your terminal on Workspace 1 and type `haku` or `hakunet` for a little surprise. To close them, just append the 'clear' argument (e.g., `haku clear`).
- Cava Underbar: To toggle a Cava visualizer right below Waybar, select Cava Underbar from the Haku Menu. It automatically hides during fullscreen and reappears when you exit. To disable it completely, just toggle it again in the Haku Menu.