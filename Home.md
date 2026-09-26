Velox UI Wiki
Modern premium Roblox UI library — black/gray themes, forced loading animation, optional nametags, freehand builder.
Raw load:
```lua
local Velox = loadstring(game:HttpGet("https://raw.githubusercontent.com/DukeBigglesworth/Velox-UI/refs/heads/main/Creation"))()
```
---
Table of Contents
Installation
Quick Start
CreateWindow
Tabs & Elements
Themes
Nametags
Notifications
Freehand UI (`createUI`)
Sounds
Icons
Examples
---
Installation
Publish the library ModuleScript / raw file to GitHub (or use the raw link above).
In your script:
```lua
local Velox = loadstring(game:HttpGet("YOUR_RAW_URL"))()
```
Requires an executor with `HttpGet` / `loadstring`. For web images (`LoadWebAsset`), `writefile` + `getcustomasset` help.
---
Quick Start
```lua
local Velox = loadstring(game:HttpGet("https://raw.githubusercontent.com/DukeBigglesworth/Velox-UI/refs/heads/main/Creation"))()

local Window = Velox:CreateWindow({
    Title = "My Script",
    Theme = "Obsidian",
    Nametags = false,
})

local Main = Window:CreateTab("Main", Velox.Icons.Home)

Main:CreateToggle({
    Name = "Example",
    Default = false,
    Callback = function(value)
        print(value)
    end
})
```
The VELOX loading animation always plays once when the window is created.
---
CreateWindow
```lua
local Window = Velox:CreateWindow({
    Title = "My Hub",
    SubTitle = "v1.0",
    Size = UDim2.fromOffset(680, 480),
    Theme = "Obsidian",          -- see Themes
    Orientation = "Vertical",    -- "Vertical" or "Horizontal"
    MinimizeKey = Enum.KeyCode.RightControl,
    ShowProfile = true,
    ShowSearch = true,
    ShowSettings = true,
    MobileToggle = true,
    Role = "Owner",              -- Owner, Admin, Mod, Staff, VIP, Premium, Free
    Nametags = false,            -- false | true | "custom"
    DefaultNametag = {},         -- used when Nametags = true
    CustomNametag = {},          -- used when Nametags = "custom"
    BackgroundImage = "",        -- image URL (Google/Imgur/direct)
    Logo = "",                   -- titlebar logo URL or asset id
})
```
Option	Type	Default	Description
`Title`	string	`"Velox UI"`	Window title
`Theme`	string	`"Obsidian"`	Theme key
`Size`	UDim2	`680×480`	Window size
`Nametags`	bool / `"custom"`	`false`	Off / built-in / custom config
`Role`	string	`"Free"`	Script role for nametag/badge
`ShowSettings`	bool	`true`	Settings drawer
`BackgroundImage`	string	`""`	Web or asset image for window bg
---
Tabs & Elements
```lua
local Tab = Window:CreateTab("Name", Velox.Icons.Home)
```
Section
```lua
Tab:CreateSection("Combat")
```
Paragraph
```lua
Tab:CreateParagraph({
    Title = "Info",
    Content = "Long description text here."
})
```
Button
```lua
Tab:CreateButton({
    Name = "Click Me",
    Callback = function() end
})
```
Toggle
```lua
Tab:CreateToggle({
    Name = "Enable",
    Default = false,
    Callback = function(value) end
})
-- returns { Set = function(v), Value = function() end }
```
Slider
```lua
Tab:CreateSlider({
    Name = "Speed",
    Min = 0,
    Max = 100,
    Default = 50,
    Suffix = "",
    Callback = function(value) end
})
```
Dropdown
```lua
Tab:CreateDropdown({
    Name = "Mode",
    Items = {"A", "B", "C"},
    Default = "A",
    MultiSelect = false,
    Callback = function(value) end
})
```
Keybind
```lua
Tab:CreateKeybind({
    Name = "Toggle Key",
    Default = Enum.KeyCode.E,
    Callback = function(key) end
})
```
Color Picker
```lua
Tab:CreateColorPicker({
    Name = "Accent",
    Default = Color3.fromRGB(90, 140, 255),
    Callback = function(color) end
})
```
Input
```lua
Tab:CreateInput({
    Name = "Username",
    Placeholder = "Type...",
    Default = "",
    Callback = function(text) end
})
```
---
Themes
Built-in keys:
`Obsidian` — dark blue-gray (default)
`Midnight` — deep blue / cyan accent
`TokyoPurple` — purple
`Cyberpunk` — yellow/black
`Emerald` — green
`Crimson` — red
```lua
Theme = "TokyoPurple"
```
Settings drawer includes a theme dropdown and UI scale slider.  
Background image: pass `BackgroundImage = "https://..."` or use `Window.SetBackgroundImage(url)` when available.
---
Nametags
```lua
-- Off
Nametags = false

-- Built-in (role-based)
Nametags = true,
Role = "Owner",
DefaultNametag = {
    Title = "OWNER",
    Subtitle = "Script Creator",
    Color = Color3.fromRGB(255, 215, 0),
},

-- Fully custom
Nametags = "custom",
CustomNametag = {
    Title = "MY TAG",
    Subtitle = "Custom",
    Color = Color3.fromRGB(90, 140, 255),
    Animation = "Rainbow", -- or Pulse, Bobbing, Neon Glow, None
},
```
When nametags are enabled, Settings shows:
Show Overhead Tag toggle
OPEN NAMETAG STUDIO (edit title, colors, animation, images)
Players cannot self-assign Owner/Admin roles — roles are developer-controlled.
---
Notifications
```lua
Velox:Notify({
    Title = "Success",
    Content = "Something happened.",
    Type = "Success",  -- Success | Error | Warning | Info
    Duration = 4,
})
```
Appear in the bottom-right, stack upward, fixed card size.
---
Freehand UI (`createUI`)
Build small panels without the full window:
```lua
local Panel = Velox.createUI(320, 380, UDim2.fromScale(0.7, 0.5), "Flight", "Obsidian")

Panel:AddButton({
    Text = "Enable",
    Callback = function() end
})

Panel:AddToggle({
    Text = "Noclip",
    Default = false,
    Callback = function(v) end
})

Panel:AddCard({ Size = UDim2.new(1, 0, 0, 40) })
```
Mini windows include:
Drag (screen-clamped)
Minimize (`–`)
Close (`×`)
Same theme colors as the key you pass
---
Sounds
```lua
Velox.Sounds.Enabled = true
Velox.Sounds.Volume = 0.35
```
IDs: `Click`, `Toggle`, `Notify`, `Atmosphere`, `Materialize`, `Harmonic`  
Loading screen plays atmosphere + materialize + harmonic automatically.
---
Icons
Use with tabs:
```lua
Velox.Icons.Home
Velox.Icons.Settings
Velox.Icons.Sword
Velox.Icons.Eye
Velox.Icons.User
Velox.Icons.Sliders
-- see library for full list
```
---
Examples
Vertical script (everything in tabs)
```lua
local Window = Velox:CreateWindow({
    Title = "Demo",
    Theme = "Obsidian",
    Nametags = false,
})

local Main = Window:CreateTab("Main", Velox.Icons.Home)
Main:CreateToggle({ Name = "Speed", Default = false, Callback = print })
Main:CreateSlider({ Name = "WalkSpeed", Min = 16, Max = 200, Default = 16, Callback = function(v)
    local h = game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if h then h.WalkSpeed = v end
end })
```
Horizontal + mini panels
```lua
local Window = Velox:CreateWindow({ Title = "Demo", Theme = "Midnight", Nametags = false })
local Tab = Window:CreateTab("Movement")

Tab:CreateButton({
    Name = "Open Flight",
    Callback = function()
        local mini = Velox.createUI(300, 360, UDim2.fromScale(0.72, 0.5), "Flight", "Midnight")
        mini:AddToggle({ Text = "Fly", Default = false, Callback = print })
    end
})
```
Custom nametag
```lua
Velox:CreateWindow({
    Title = "VIP Hub",
    Nametags = "custom",
    CustomNametag = {
        Title = "VIP",
        Subtitle = "Supporter",
        Color = Color3.fromRGB(185, 110, 255),
        Animation = "Rainbow",
    },
})
```
---
Tips
Always set `Nametags = false` unless you want overhead tags.
Windows are drag-clamped to the screen.
Notifications = bottom-right.
Loading animation is forced on every `CreateWindow`.
For Google/Imgur backgrounds, executor needs `writefile` + `getcustomasset`.
---
Credits
Velox UI — Library by Schwein  
Modern Roblox UI toolkit for scripts and hubs.