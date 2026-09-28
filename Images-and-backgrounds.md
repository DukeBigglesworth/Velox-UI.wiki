# Images and Backgrounds

Velox accepts Roblox asset IDs, direct image URLs, and image addresses copied from Google Images. Paste the image address rather than the general Google search page.

Set the background when creating a window:

```lua
local window = Velox:CreateWindow({
    Title = "Image Demo",
    BackgroundImage = "https://example.com/image.jpg",
    BackgroundImageTransparency = 0.18,
})
```

Change or clear the image later:

```lua
window:SetBackgroundImage("https://example.com/another-image.png")
window:SetBackgroundImage("")
```

The Customizer includes a main UI background field. Nametag backgrounds use the same image loader. Remote image downloads require the executor's HTTP and local asset functions; Roblox must be able to load the resulting asset.
