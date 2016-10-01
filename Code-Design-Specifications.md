Code written for Nevermore should fit Nevermore's uniform style. This includes clear, concise, and accurate documentation as well as naming conventions.

Code should always begin with the authors, as well as a brief description of its contents. The authors and credit should be preceded by an `@` symbol and the description should be preceded by a tab. In-depth explanations should go in the Nevermore README files.
```lua
-- @author Quenty
-- @author Narrev
-- @original https://github.com/PolymerElements/paper-ripple/blob/master/paper-ripple.html
--	Paper ripple from material design, based off of Polymer's algorithms.
```

All variables should be written in PascalCase. Generally the order of declarations at the beginning of the script go as such:

1. Services
2. Nevermore
3. Nevermore Retrievals
 + Modules
 + Events
 + Other
4. Localized functions
5. Config
6. Declarations for module
```lua
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Retrieve = require(ReplicatedStorage:WaitForChild("NevermoreEngine"))
local Maid = Retrieve:Module("Maid")
local ChatEvent = Retrieve:Event("ChatEvent")

local sub = string.sub

local ImageSize = 24

local Object = {}
```

Object-Oriented Programming is generally the best way to go. Do it!
