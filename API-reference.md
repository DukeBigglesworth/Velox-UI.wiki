# API Reference

## `Velox:CreateWindow(options)`

Common options:

| Option | Default | Purpose |
| --- | --- | --- |
| `Title` | `"Velox UI"` | Main window title |
| `SubTitle` | library subtitle | Small line beneath the title |
| `Size` | 680 × 480 | Window size as a `UDim2` |
| `Preset` | `Classic` | `Classic`, `Topbar`, `Rail`, or `Command` |
| `Theme` | `Obsidian` | Built-in color theme |
| `BackgroundImage` | empty | Background image address or asset ID |
| `BackgroundImageTransparency` | `0.18` | Image transparency from 0 to 1 |
| `ShowSearch` | `true` | Show widget search where the layout has room |
| `MobileToggle` | `true` | Show the draggable minimized bubble |
| `MinimizeKey` | Right Control | Keyboard shortcut for minimizing |

The returned window object includes `CreateTab`, `SetTheme`, `SetBackgroundImage`, `SetLogo`, `ToggleScanlines`, `ToggleVignette`, `ToggleRainbowBorder`, and `OpenCustomizer`.

## Tabs and widgets

`window:CreateTab(name, icon)` returns a tab object. Use its `Create...` methods to add controls. Buttons and widgets accept a `Callback` function where applicable. Dropdown choices are supplied through `Items`.

Each tab object also has `Clear()` to remove its widgets. The window's `Tabs` array contains the tabs that have been created.
