Installing Nevermore can be done by opening up ROBLOX Studio and pasting the following into your command bar:

```lua
local h = game:GetService("HttpService")
local e = h.HttpEnabled
h.HttpEnabled = true
loadstring(h:GetAsync("https://raw.githubusercontent.com/Quenty/NevermoreEngine/master/Install.lua"))()
h.HttpEnabled = e
```