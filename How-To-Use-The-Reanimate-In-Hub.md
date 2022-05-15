1. Copy The Code:

```lua
Options = {
	["Jitteryness"] = Vector3.new(30.5,0,0), -- Velocity
	["Type"] = "Raw", -- Raw (Simple), Fling, Bullet
	["InstantBullet"] = {
		["Bool"] = true, -- Enables it
		["SmartLock"] = true -- Locks Bullet On Head On Hold; Disables "Bullet Follow Pointer" Thingy on hold.
	}, -- Type has to be Bullet/Godmode
	["R15Method"] = "Align", -- Align,AlignMax Or CFrame
	["R6Method"] = "Align", -- Align,AlignMax Or CFrame
	["BonusProperties"] = true, -- Net, and other stuff.
	["RigAnimations"] = true, -- Enables Default Animate
	["LoadLibrary"] = false -- Loads LoadLibrary for scripts that still use it.
}
loadstring(game:HttpGet("https://raw.githubusercontent.com/StrokeThePea/CatwareReanimate/main/src/Source.lua"))()
```

2. Config The Options Table as you want, feel free to even put it on top.
3. Put the loadstring in a button.
4. Done