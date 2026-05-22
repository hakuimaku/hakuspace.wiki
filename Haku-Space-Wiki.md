# Haku Space Wiki

After install.sh and first boot into hyprland, you should run script `updatetheme` (type `updatetheme` in terminal) to update font and color for Haku Space if they aren't synchronize.

## 1) ⚙️ Hyprland Configuration
- Path: `~/.config/hypr`
- Main configs: `hyprland.lua` and `keybinding.lua`.

---

## 2) 🎨 Global Font & Color Mechanism
- Global desktop variables are stored in `~/.config/hypr/env.lua`.
- When you select Change Theme via the Haku Menu (SUPER + TAB), you can pick a font and enter the font size.
- When you set a wallpaper, pywal and colorthief will automatically grab the colors and apply them.
- Once selected, scripts named `gen-...-style.sh` (in `~/.local/bin`) will automatically reload the corresponding config files, updating the font and color across all related apps. (List of apps that will be affected: [Here](https://github.com/hakuimaku/hakuspace/wiki/Important-Note#3-manual-customization) ).
- Scripts used for changes (located at `~/.local/bin`)
  - `updatetheme`: The main theme updater.
  - `changetheme`: Allows you to pick fonts.
  - `wallselect` & `wallmpvselect`: Handles color changes based on your wallpaper.
- Note: Avoid modifying `env.lua` manually.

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