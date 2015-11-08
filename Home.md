# Prerequisites

1. Lightroom 6+ or Lightroom CC
2. Any USB MIDI controller (eg: Korg nanoKONTROL, etc.)

# Installation

1. In Lightroom, add the MIDI2LR plugin by going to File>Plugin-Manager>Add and navigating to and selecting the MIDI2LR.lrplugin folder.
2. The MIDI2LR application should automatically launch. If it is closed, it can be launched by going to File>Plug-in Extras>Start MIDI2LR
3. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings.

# Updating From a Previous Version

1. Close the MIDI2LR application if running
2. In Lightroom, remove the old MIDI2LR plugin by going to File>Plugin-Manager>Remove
3. Add the new MIDI2LR plugin by going to File>Plugin-Manager>Add and navigating to and selecting the MIDI2LR.lrplugin folder


# FAQ/Known Issues
1. Motorized faders stop working after upgrading MIDI2LR. Closing the MIDI2LR app then restarting LR or rebooting the computer should fix this. This appears to be a LR issue.
2. Motorized faders move slightly when new picture selected. This appears to be due to rounding error in current version. Planning to change handling of MIDI:LR parameter conversion to address this.
3. We've had some real problems with temperature adjustments, and I disabled the range limits to address those, though I realize that created issues for others. You can customize your own installation to enable temperature limits by editing the MIDI2LR_Client.lua file in Notepad or another plain text editor. [Сергей Кузнецов (Sergei) produced a video detailing the process](https://youtu.be/sYBzeSZ91tY). Just change the following section by removing the double dash (**--**) at the beginning of the lines. The double dash commented out the range adjustments. Don't remove the double dash from the `-- map midi range to develop parameter range` comment.

```lua
function midi_lerp_to_develop(param, midi_value)
    -- map midi range to develop parameter range
    local min,max = LrDevelopController.getRange(param)
--    if(param == 'Temperature') then
--        min = 3000
--        max = 9000
--    end
    
    local result = midi_value/127 * (max-min) + min
    return result
end

function develop_lerp_to_midi(param)
    -- map develop parameter range to midi range
    local min, max = LrDevelopController.getRange(param)
--    if(param == 'Temperature') then
--        min = 3000
--        max = 9000
--    end
    
    local result = (LrDevelopController.getValue(param)-min)/(max-min) * 127
    return result
end
```

# Project Plan: Next Steps
1. Move conversion from LR range to controller range from lua code to c++ code. Goals: remove the unwanted fader motor action caused by rounding errors, and prepare the application for wide-range MIDI control codes. 
2. Implement NRPN MIDI message handling. This will help with the wide-range parameters such as Color Temperature, as sensitivity of control can then be altered by speed of movement.