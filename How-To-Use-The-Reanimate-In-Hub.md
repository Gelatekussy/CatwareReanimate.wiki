1. Copy The Code:

```lua
Options = {
        ["Jitteryness"] = Vector3.new(29,0,0), -- Velocity
        ["Type"] = "Raw", -- Raw (Simple), Fling, Bullet, Godmode
        ["InstantBullet"] = true, -- Type has to be Bullet or Godmode
        ["R15Method"] = "Align", -- Align,AlignMax Or CFrame
        ["R6Method"] = "Align", -- Align,AlignMax Or CFrame
        ["BonusProperties"] = true -- Net, and other stuff.
}
loadstring(game:HttpGet("https://raw.githubusercontent.com/StrokeThePea/CatwareReanimate/main/src/Source.lua"))()
```

2. Config The Options Table as you want, feel free to even put it on top.
3. Put the loadstring in a button.
4. Done