# Prerequisites
1. Lightroom 6+ or Lightroom CC
2. Any USB MIDI controller (eg: Korg nanoKONTROL, etc.)

# Installation
1. In Lightroom, add the MIDI2LR plugin by going to File>Plugin-Manager>Add and navigating to and selecting the MIDI2LR.lrplugin folder.
2. The MIDI2LR application should automatically launch. If it is closed, it can be launched by going to File>Plug-in Extras>Start MIDI2LR
3. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings.

# Instructions
The rest of this wiki has details about the various software features.

# Updating From a Previous Version
1. Close the MIDI2LR application if running
2. In Lightroom, remove the old MIDI2LR plugin by going to File>Plugin-Manager>Remove
3. Exit Lightroom (it hangs on to the old plugin if it's still running).
4. Start Lightroom, and add the new MIDI2LR plugin by going to File>Plugin-Manager>Add and navigating to and selecting the MIDI2LR.lrplugin folder


# FAQ/Known Issues
1. Motorized faders stop working after upgrading MIDI2LR. Closing the MIDI2LR app then restarting LR should fix this. This is a LR issue.
2. Motorized faders move slightly when new picture selected. This appears to be due to rounding error in current version. Planning to change handling of MIDI:LR parameter conversion to address this.


# Project Plan: Next Steps
1. Move conversion from LR range to controller range from lua code to c++ code. Goals: remove the unwanted fader motor action caused by rounding errors, and prepare the application for wide-range MIDI control codes. 
2. Implement NRPN MIDI message handling. This will help with the wide-range parameters such as Color Temperature, as sensitivity of control can then be altered by speed of movement.