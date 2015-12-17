# Prerequisites
1. Lightroom 6+ or Lightroom CC
2. Any USB MIDI controller (eg: Korg nanoKONTROL, etc.)
3. Windows 7/8/10 or OSX 10.9+

# Version History
[See version history page of this wiki.](https://github.com/rsjaffe/MIDI2LR/wiki/Version-History)

# Installation
1. Download the MIDI2LR zip file.
2. Unzip the plugin and move the MIDI2LR.lrplugin folder to the location where you want to store plugins.
3. In Lightroom, add the MIDI2LR plugin by going to File>Plugin-Manager>Add and navigating to and selecting the MIDI2LR.lrplugin folder.
4. The MIDI2LR application should automatically launch. If it is closed, it can be launched by going to File>Plug-in Extras>Start MIDI2LR
5. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings.

If you need more details, [Jeffrey Friedl has extensive plugin installation instructions](http://regex.info/blog/lightroom-goodies/plugin-installation).

# Instructions
The rest of this wiki has details about the various software features.

# Updating From a Previous Version
1. Close the MIDI2LR application if running
2. Exit Lightroom (it hangs on to the old plugin if it's still running).
3. Delete the old MIDI2LR.lrplugin folder
4. Copy the new MIDI2LR.lrplugin folder to the location where the old version was.
5. Start Lightroom

# FAQ/Known Issues
1. Motorized faders stop working after upgrading MIDI2LR. Closing the MIDI2LR app then restarting LR should fix this. This is a LR issue.
2. Motorized faders move slightly when new picture selected. This appears to be due to rounding error in current version. Planning to change handling of MIDI:LR parameter conversion to address this.
3. Remember to save your mappings in the app. Any settings you make on the Options dialog are automatically saved by Lightroom. However, the button/knob mapping is managed by the app, so you need to hit the *Save* button in the app to save them.
4. If *save* in app fails, user isn't notified. Make sure you save the settings to a location for which you have privileges, *not* the program directory. This will be fixed in 0.8.0.
5. Version 0.7.0 only. If limits not set for tint slider, tint control won't work. Workaround: reload the plugin from the Plugin Manager menu, _or_, open up limits section of options dialog (see https://github.com/rsjaffe/MIDI2LR/wiki/Set-options-dialog for details) then press the OK button. This will be fixed in 0.8.0. This problem comes from a timing bug in Lightroom during program startup.