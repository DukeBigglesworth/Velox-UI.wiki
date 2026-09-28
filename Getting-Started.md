# Getting Started

## Load the library

Use the latest raw Gist URL so your script gets the current library file:

```lua
local Velox = loadstring(game:HttpGet("https://gist.githubusercontent.com/DukeBigglesworth/656085fae540b03e3c33901b6b2274b5/raw/gistfile1.txt"))()
```

A raw URL containing a commit hash is fixed to that revision. It will not pick up later edits to the Gist.

## Create a window and tab

```lua
local window = Velox:CreateWindow({
    Title = "My Script",
    SubTitle = "Tools",
    Preset = "Classic",
    Theme = "Obsidian",
})

local home = window:CreateTab("Home", Velox.Icons.Home)
home:CreateSection("Start here")
home:CreateParagraph({
    Title = "Ready",
    Content = "Add the controls for your script to this tab.",
})
```

`CreateWindow` returns the window object. `CreateTab` returns a tab object, and widgets are added to that tab.
