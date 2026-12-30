
--[[
    NUMHUB
    by num num
    Version 1.0
]]

--==================================================
-- LOAD WINDUI
--==================================================

local WindUI = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua"
))()

--==================================================
-- CREATE WINDOW
--==================================================

local Window = WindUI:CreateWindow({
    Title = "NumHub",
    Icon = "box",
    Author = "by num num",
    Folder = "NumHub",

    Size = UDim2.fromOffset(600, 460),
    MinSize = Vector2.new(500, 350),

    Theme = "Dark",
    Transparent = true,
    Resizable = true,

    SideBarWidth = 180,
    HideSearchBar = false,
})

Window:Tag({
    Title = "v1.0",
    Color = Color3.fromHex("#8B5CF6"),
})

--==================================================
-- HUBS TAB
--==================================================

local Hubs = Window:Tab({
    Title = "Hubs",
    Icon = "layout-grid",
})

Hubs:Section({
    Title = "Hub Collection",
})

Hubs:Paragraph({
    Title = "Welcome to NumHub",
    Desc = "Your personal Roblox script collection. More hubs coming soon!",
})

Hubs:Section({
    Title = "Coming Soon",
})

Hubs:Paragraph({
    Title = "New Hubs",
    Desc = "Additional hubs will be added in future updates.",
})

--==================================================
-- SCRIPTS TAB
--==================================================

local Scripts = Window:Tab({
    Title = "Scripts",
    Icon = "code",
})

Scripts:Section({
    Title = "Available Scripts",
})

Scripts:Paragraph({
    Title = "Script Collection",
    Desc = "Choose a script and press its button to execute it.",
})

--==================================================
-- VOXEL WARS
--==================================================

Scripts:Button({
    Title = "Voxel Wars",
    Desc = "Execute Voxel Wars script",
    Icon = "swords",

    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/nnum8768-cpu/Scripts/refs/heads/main/voxel%20wars.lua"))()
    end
})

--==================================================
-- DRAW ME
--==================================================

Scripts:Button({
    Title = "Draw Me",
    Desc = "Execute Draw Me script",
    Icon = "palette",

    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/nnum8768-cpu/Scripts/refs/heads/main/Draw%20me.lua"))()
    end
})

--==================================================
-- ABOUT TAB
--==================================================

local About = Window:Tab({
    Title = "About",
    Icon = "info",
})

About:Section({
    Title = "About NumHub",
})

About:Paragraph({
    Title = "NumHub",
    Desc = "A personal collection of Roblox scripts.",
})

About:Paragraph({
    Title = "Creator",
    Desc = "by num num",
})

About:Paragraph({
    Title = "Version",
    Desc = "Version 1.0",
})

About:Paragraph({
    Title = "UI Library",
    Desc = "Powered by WindUI.",
})

--==================================================
-- END
--==================================================
