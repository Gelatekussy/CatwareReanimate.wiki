1. Get A Unconverted FD Script.
2. Copy The Code:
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
3. Put it at the top of script.
4. Configure options table as how you want to.
5. Do the basic stuff such as get "loadlibrary" and delete damage functions
6. If your script requires an align, just align it (Make sure to locate the hat by game.Players.LocalPlayer.Character["HatName"].Handle)
7. Done