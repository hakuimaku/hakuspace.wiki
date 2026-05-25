# Important Note
**⚠️ Crucial notes if you’re using this as your main desktop (Skip this if you’re just here to reference the configs)**

## 1) Core Services
- Haku Space relies on Pipewire (Audio), NetworkManager (Internet), Blueman (Bluetooth), and power-profiles-daemon (Power).
- Monitor: eDP-1.
- Remove competing services to avoid conflicts.
- Otherwise, you'll need to manually rewrite the configs.

## 2) System Core Setup Structure
This is for anyone who can't use the core services listed above. Hope it helps you find and reconfigure the alternative services you prefer.
### Monitor:
- **Dependency:** `eDP-1`
- Config: `hyprland.lua`
- Script:
  - `display_select`
  - `wallmpvselect`

### Power
- **Dependency:** `power-profiles-daemon`  
- Config: `Waybar`
- Script: 
  - `power_toggle`

### Audio
- **Dependency:** `pipewire`  
- Config: `Waybar`, `Cava`

---

Go to next page: [Here](https://github.com/hakuimaku/hakuspace/wiki/Haku-Space-Wiki)

