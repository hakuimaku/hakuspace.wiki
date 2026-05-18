# Important Note
**⚠️ Crucial notes if you’re using this as your main desktop (Skip this if you’re just here to reference the configs)**

## 1) Core Services
- Haku Space relies on Pipewire (Audio), NetworkManager (Internet), Blueman (Bluetooth), and power-profiles-daemon (Power).
- Monitor: eDP-1.
- Remove competing services to avoid conflicts.
- Otherwise, you'll need to manually rewrite the configs.
> (I’ll list which scripts and configs depend on these services soon).

---

## 2) Manual Customization
Keep an eye on these 5 pairs:

    [hyprlock] hyprlock.conf == hyprlock.conf.in

    [kitty] kitty.conf == kitty.conf.in

    [rofi] config.rasi == config.rasi.in

    [waybar] style.css == style.css.in

    [swaync] style.css == style.css.in

Make sure to keep both files in sync. I set it up this way so updatetheme and changetheme can easily swap global font variables.
To keep things simple: only edit the .in files, then open your terminal and run `updatetheme` to reload your changes.
> See more how it work: [Here](https://github.com/hakuimaku/hakuspace/wiki/Haku-Space-Overview#2-global-font-mechanism)

