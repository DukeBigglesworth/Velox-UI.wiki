# Widgets

Widgets are added through a tab object. A few common examples:

```lua
local tab = window:CreateTab("Controls", Velox.Icons.Sliders)

tab:CreateButton({
    Text = "Apply",
    Callback = function()
        print("Applied")
    end,
})

tab:CreateToggle({
    Text = "Enabled",
    Default = false,
    Callback = function(enabled)
        print(enabled)
    end,
})

tab:CreateSlider({
    Name = "Amount",
    Min = 0,
    Max = 100,
    Default = 40,
    Callback = function(value)
        print(value)
    end,
})

tab:CreateDropdown({
    Name = "Mode",
    Items = {"Balanced", "Quiet", "Fast"},
    Default = "Balanced",
    Callback = function(value)
        print(value)
    end,
})
```

Other built-in widgets include `CreateKeybind`, `CreateLabel`, `CreateParagraph`, `CreateStatus`, `CreateLog`, `CreateProgressBar`, and `CreateModuleButton`.

The search field in Classic and the horizontal layouts filters widget names across tabs and selects the first tab with a matching widget. Clear the search text to show all widgets again. If nothing matches, Velox shows an empty-state message. Rail keeps navigation compact and does not include search.
