# Layouts and Themes

## Layout presets

Set `Preset` in `CreateWindow`:

| Preset | Navigation | Good fit |
| --- | --- | --- |
| `Classic` | Left sidebar | General purpose windows |
| `Topbar` | Tabs across the top | Wide content and short tab names |
| `Rail` | Labeled icon rail on the right | Compact navigation |
| `Command` | Floating dock along the bottom | A focused control panel |

Example:

```lua
local window = Velox:CreateWindow({
    Title = "Dashboard",
    Preset = "Command",
    Theme = "Midnight",
})
```

`Orientation = "Horizontal"` remains supported and selects the Topbar layout when `Preset` is not set.

## Color themes

Available themes are `Obsidian`, `Midnight`, `TokyoPurple`, `Cyberpunk`, `Emerald`, `Crimson`, and `RGB`.

```lua
window:SetTheme("Emerald")
```

The theme switch recolors existing Velox windows, mini windows, custom UI windows, controls, and outlines. RGB keeps the surfaces dark while cycling the accent colors and outlines.
