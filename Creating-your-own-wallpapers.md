Desktop background in MineOS is simple [GUI object](https://github.com/IgorTimofeev/MineOS/wiki/GUI-APi#guiobjectx-y-width-height) that is managed by the system. Wallpapers are small applications which providing drawing method for this object and (if needed) a configuration method for the settings app. 

![preview](https://github.com/IgorTimofeev/MineOS/assets/33802666/0cfc4ea2-a730-4977-99a4-efdd121b6dd4)

# Creating your own wallpapers
If you want to make custom wallpaper for your beautiful system, start by creating a new directory with extension `.wlp` under the `/Wallpapers/`. For example, i will create `/Wallpapers/Random.wlp`.

The only required file under your directory is `Main.lua`. This script should return table that contains `draw`, and, optionally, `configure` functions. The `draw` function will receive GUI object instance where you can render your wallpaper. Use [Screen API](https://github.com/IgorTimofeev/MineOS/wiki/Screen-API) for drawing. The `configure` function will receive [layout](https://github.com/IgorTimofeev/MineOS/wiki/GUI-API#guilayoutx-y-width-height-columncount-rowcount-extends-guicontainer) instance where you can place some controls that will be shown under the wallpapers tab in MineOS settings.

Let's see example of main wallpaper script:
```lua
local screen = require("Screen")

local points = {}
local limit = 20
local backgroundColor = 0x0F0F0F
local pointColor = 0xFFFFFF

return {
    draw = function(object)
        -- Spawning points
        table.insert(points, {
            x = math.random(0, object.width  - 1),
            y = math.random(0, object.height - 1)
        })

        -- Remove out of limit points
        if #points > limit then
            table.remove(points, 1, #points - limit)
        end

        -- Clearing area
        screen.drawRectangle(object.x, object.y, object.width, object.height, backgroundColor, 0, " ")

        -- Drawing points
        for i = 1, #points do
            screen.set(object.x + points[i].x, object.y + points[i].y, pointColor, 0, " ")
        end
    end 
}
```

![Random wallpaper preview](https://github.com/IgorTimofeev/MineOS/assets/33802666/6701022a-d5a4-4459-ba01-ed74a12ab44e)

# Configuration method
Now we want our wallpaper to be configurable in the settings. Let's improve the script to store config in file and make some controls for these settings.
```lua
local screen = require("Screen")
local system = require("System")
local filesystem = require("Filesystem")
local GUI = require("GUI")

-- Create config table
local config = {
    limit = 20,
    backgroundColor = 0x0F0F0F,
    pointColor = 0xFFFFFF
}

-- Resolve the Config.cfg path in the wallpaper directory
local configPath = filesystem.path(system.getCurrentScript()) .. "Config.cfg"

-- Add all values that are stored in the Config.cfg to our config table
if filesystem.exists(configPath) then
    for key, value in pairs(filesystem.readTable(configPath)) do
        config[key] = value
    end
end

-- Make function to save config table to Config.cfg
local function saveConfig()
    filesystem.writeTable(configPath, config)
end

local points = {}

return {
    draw = function(object)
        -- Spawning points
        table.insert(points, {
            x = math.random(0, object.width  - 1),
            y = math.random(0, object.height - 1)
        })

        -- Remove out of limit points
        if #points > config.limit then
            table.remove(points, 1, #points - config.limit)
        end

        -- Clearing area
        screen.drawRectangle(object.x, object.y, object.width, object.height, config.backgroundColor, 0, " ")

        -- Drawing points
        for i = 1, #points do
            screen.set(object.x + points[i].x, object.y + points[i].y, config.pointColor, 0, " ")
        end
    end,

    configure = function(layout)
        -- Add selector for the background color
        layout:addChild(GUI.colorSelector(1, 1, 36, 3, config.backgroundColor, "Background color")).onColorSelected = function(_, object)
            config.backgroundColor = object.color

            -- Save config to file when parameter has changed
            saveConfig()
        end

        -- Add selector for the point color
        layout:addChild(GUI.colorSelector(1, 1, 36, 3, config.pointColor, "Point color")).onColorSelected = function(_, object)
            config.pointColor = object.color
            saveConfig()
        end
    end
}
```

![Configuration preview](https://github.com/IgorTimofeev/MineOS/assets/33802666/4d1c783e-0938-4b2b-97ad-9a357a181d37)
