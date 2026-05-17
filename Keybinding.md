# Keybindings (Hyprland, Lua-based) — Haku Space

**Legend**
- `mainMod` = `SUPER`
- `terminal` = `kitty`
- `fileManager` = `nemo`
- `browser` = `zen-browser`
- `menu` = `rofi -show drun`

---

## 1) Applications

| Keybinding              | Action                                |
|-------------------------|---------------------------------------|
| SUPER + Q               | Open terminal (`kitty`)               |
| SUPER + E               | Open file manager (`nemo`)            |
| SUPER + B               | Open browser (`zen-browser`)          |
| SUPER + R               | Open app launcher (`rofi -show drun`) |
| SUPER + period          | Open emoji picker (rofi emoji)        |
| SUPER + N               | Notification center (swaync-client)   |

---

## 2) Window Management

| Keybinding            | Action                                             |
|-----------------------|----------------------------------------------------|
| SUPER + C             | Close active window                                |
| SUPER + W             | Toggle floating mode                               |
| SUPER + F             | Toggle fullscreen                                  |
| SUPER + SHIFT + F     | Exit fullscreen                                    |
| SUPER + mouse:272     | Drag/move window (hold & drag)                     |
| SUPER + mouse:273     | Resize window (hold & drag)                        |

---

## 3) Focus and Workspace

| Keybinding                   | Action                                    |
|------------------------------|--------------------------------------------|
| SUPER + Left/Right/Up/Down   | Move focus in direction                    |
| SUPER + [1-9,0]              | Switch to workspace 1-10                   |
| SUPER + SHIFT + [1-9,0]      | Move active window to workspace 1-10       |
| SUPER + S                    | Toggle special workspace "magic"           |
| SUPER + SHIFT + S            | Move window to special workspace "magic"   |
| SUPER + mouse_up             | Workspace next (e+1)                       |
| SUPER + mouse_down           | Workspace previous (e-1)                   |

---

## 4) Screenshots / Media / Scripts

| Keybinding            | Action                                                            |
|-----------------------|-------------------------------------------------------------------|
| SUPER + P             | Region screenshot (`grim` + `slurp` + `swappy` + copy clip)      |
| SUPER + SHIFT + P     | Fullscreen screenshot (as above, no region)                      |
| SUPER + V             | Clipboard menu (`~/.local/bin/clip_menu`)                        |
| SUPER + F11           | Screen record (`~/.local/bin/record`)                            |
| SUPER + TAB           | Quick settings (`~/.local/bin/quick_settings`)                   |
| SUPER + A             | Toggle Waybar (`~/.local/bin/waybar_toggle`)                     |
| SUPER + K             | Display select (`~/.local/bin/display_select`)                   |
| SUPER + Y             | Wallpaper select (`~/.local/bin/wallselect`)                     |
| SUPER + SHIFT + Y     | Video wallpaper select (`~/.local/bin/wallmpvselect`)            |
| SUPER + T             | Toggle cava visualizer (`~/.local/bin/cava_manager --toggle`)    |

---

## 5) Display / Night Light

| Keybinding            | Action                                          |
|-----------------------|-------------------------------------------------|
| SUPER + L             | Night light on (`hyprsunset --temperature 3000`)|
| SUPER + SHIFT + L     | Night light off (`pkill hyprsunset`)            |

---

## 6) Laptop Multimedia & Brightness

| Keybinding                 | Action                                                                |
|----------------------------|-----------------------------------------------------------------------|
| XF86AudioRaiseVolume       | Volume up (`wpctl set-volume -l 1 @DEFAULT_AUDIO_SINK@ 2%+`)         |
| XF86AudioLowerVolume       | Volume down (`wpctl set-volume @DEFAULT_AUDIO_SINK@ 2%-`)            |
| XF86AudioMute              | Toggle mute (`wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle`)            |
| XF86AudioMicMute           | Toggle mic mute (`wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle`)      |
| XF86MonBrightnessUp        | Brightness up (`brightnessctl -e4 -n2 set 2%+`)                       |
| XF86MonBrightnessDown      | Brightness down (`brightnessctl -e4 -n2 set 2%-`)                     |

---

## 7) Media Keys (playerctl)

| Keybinding            | Action                         |
|-----------------------|--------------------------------|
| XF86AudioNext         | Next track (`playerctl next`)  |
| XF86AudioPause        | Play/Pause (`playerctl play-pause`)|
| XF86AudioPlay         | Play/Pause (`playerctl play-pause`)|
| XF86AudioPrev         | Previous track (`playerctl previous`)|
