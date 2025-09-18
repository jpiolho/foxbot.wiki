When making waypoints, certain maps require some more advanced logic so that the bots behave properly. The original Foxbot includes scripts however it is limited in it's capabilities and future expandability as the code that parses this custom scripting language is complex. So, as an alternative Foxbot-JP includes the option for Lua scripts that can be used instead. <ins>The mod is still backwards compatible with the original scripts</ins>.

When loading a map, the mod will search the `script` directory for `<mapname>.lua`, if this is found then it'll attempt to load the script in Lua mode. If not, it'll attempt to load the classical `<mapname>_fb.cfg` script.

In order to be simple to convert old scripts into Lua, the way you script was designed to be similar to the original scripting language.

The lua version is 5.4.7 and is included via [minilua](https://github.com/edubart/minilua)

# Quickstart
```lua
-- The following code is executed right away, like `on_start` from the original script
SetPoint(1, Blue, Available) -- Sets control point 1 available to the Blue team
SetPoint(2, Red, Unavailable) -- Sets control point 2 unavailable to the Red team
SetPoint(3, Blue | Red, Available) -- Sets the control point 3 available to both Blue and Red team

-- Register a function callback for #Msg1
OnMsg("#Msg1", function()
  -- This function will execute when the message #Msg1 happens

  SetPoint(1, Blue, Unavailable)

  -- Checks if control point 2 is available to the blue team
  if IsPoint(2, Blue, Available) then 
    SetPoint(3, Red, Unavailable)
  end
end)
```

## Globals
`Blue = 1 << 0`

`Red = 1 << 1`

`Yellow = 1 << 2`

`Green = 1 << 3`

`Available = 1`

`NotAvailable = 0`

## Functions

### OnMsg
`OnMsg(message: string, callback: function)`

Registers a `callback` function that will be called when the specified `message` occurs in-game.

You can call this function multiple times for the same `message`. All the `callback` handlers will be added and executed in order.

### SetPoint
`SetPoint(id: int, team_flag: int, available: bool)`

Sets a control point available flag for the specified `team_flag` teams. `id` must be between 1 and 8

### IsPoint
`IsPoint(id: int, team_flag: int, available: bool)`

Returns 1 if the specified `id` control point is available to all the `team_flag` teams. `id` must be between 1 and 8

## Libraries
The following Lua standard libraries are available:
* string
* table
* math
* utf8
* coroutine

## Notes

Out of the box, Lua offers variables and functions which means you can already make your scripts more complex and readable. However the plan is to eventually add more functions which will allow some more unusual maps to be waypointed or allow more fine-grained bot behavior tuning.