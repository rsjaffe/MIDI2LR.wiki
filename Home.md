## On this Page
[Prerequisites](#prerequisites) | [Version History](#version-history) | [Installation](#installation) | [Instructions](#instructions) | [Updating from a Previous Version](#updating-from-a-previous-version) | [Faq/Known Issues](#faqknown-issues)

# Prerequisites
1. Lightroom 6+ or Lightroom CC
2. Any compatible USB MIDI controller (e.g. Korg nanoKONTROL, behringer BCF2000). See https://goo.gl/Ev6S8R for a list of known compatible and incompatible controllers.
3. Windows 7/8/10 or OSX 10.9+

# Version History
[See version history page of this wiki.](https://github.com/rsjaffe/MIDI2LR/wiki/Version-History)

# Installation
1. Download the MIDI2LR zip file.
2. Unzip the plugin and move the MIDI2LR.lrplugin folder to the location where you want to store plugins.
3. In Lightroom, add the MIDI2LR plugin by going to File⇢Plugin-Manager⇢Add and navigating to and selecting the MIDI2LR.lrplugin folder.
4. The MIDI2LR application should automatically launch. If it is closed, it can be launched by going to File⇢Plug-in Extras⇢Start MIDI2LR
5. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings.

If you need more details, <a href="http://regex.info/blog/lightroom-goodies/plugin-installation" target="_blank">Jeffrey Friedl has extensive generic plugin installation instructions</a>.

# Instructions
The rest of this wiki has details about the various software features.

# Updating From a Previous Version
1. Close the MIDI2LR application if running
2. Exit Lightroom (it hangs on to the old plugin if it's still running).
3. Delete the old MIDI2LR.lrplugin folder
4. Copy the new MIDI2LR.lrplugin folder to the location where the old version was.
5. Start Lightroom

# FAQ/Known Issues
1. **CPU utilization goes to 100% when exiting Lightroom** in OS X. This is a persistent bug in the MIDI2LR application that I haven't been able to fix yet. Closing MIDI2LR app prior to closing Lightroom will avoid this. Debugging assistance welcome, as I don't have an OS X version of Lightroom to test this on.
1. **Lens Corrections panel opens up instead of Transform panel when adjusting controls**. This is a Lightroom 2015.6 bug. We're going to try to wait for Adobe to fix this rather than disabling the reveal panel function in MIDI2LR. 
1. **Some faders/encoders are not updated** if more than one is assigned to the same adjustment. This is a limitation of the MIDI2LR application.
1. **Motorized faders stop working** after upgrading MIDI2LR. Closing the MIDI2LR app then restarting Lightroom should fix this. This is a Lightroom issue.
2. **Motorized faders move slightly when new picture selected**. This appears to be due to rounding error in current version. Planning to change handling of MIDI:Lightroom parameter conversion to address this.
3. Remember to **save your mappings in the app**. Any settings you make on the Options dialog are automatically saved by Lightroom. However, the button/knob mapping is managed by the app, so you need to hit the *Save* button in the app to save them.
1. Pressing the **Alt (Option) key doesn't change the display while moving a slider in MIDI2LR**. The Alt (Option) key is used with several different sliders to show an optional display that highlights what is being changed. This key is ignored when moving the slider in MIDI2LR. This is a Lightroom bug.
1. **Error Assertion failed: err == noErr**. This will occur in OSX if the app does not have execution privilege for the user. A quick fix is to, in Terminal do `chmod +x "MIDI2LR.lrplugin/MIDI2LR.app/Contents/MacOS/MIDI2LR"`. If you encounter this, please [open up an issue](https://groups.google.com/forum/#!forum/midi2lr) to notify me so I can fix the distribution files.
1. **Lightroom crashes upon starting the app**. This can occur if you put the plugin in a directory in which you don't have full privileges (appears to be mainly a Windows 10 issue). Place the plugin in another directory. I suggest using a sub-directory off your *Documents* folder, as then it will be easily accessible for updating.
1. **MIDI2LR app doesn't load profile when starting**. This can occur if you put the plugin in a directory in which you don't have full privileges. Place the plugin in another directory. I suggest using a sub-directory off your *Documents* folder, as then it will be easily accessible for updating.
1. **MIDI2LR app may crash when re-scanning for MIDI devices**. This appears to be a bug in the latest version of the Juce C++ framework. This should be fixed once the authors of Juce fix their bug. Versions of MIDI2LR prior to 0.8.0 use an older version of Juce and should not have that problem. Until we receive a revised version of Juce, I suggest closing and restarting the app to perform a re-scan if you are having this problem. 
1. **default.xml in the plugin directory gets overwritten by the application**. This is the expected behavior. Do not use the file name default.xml for your settings if you want to save your settings in the plugin directory. I recommend saving your settings elsewhere anyway, as you're less likely to accidentally overwrite or delete them when updating the plugin.
1. **Multiple copies of MIDI2LR in Windows 10 notifications center**. This is a Windows 10 bug. It adds a new line every time MIDI2LR.exe is updated. See http://answers.microsoft.com/en-us/windows/forum/windows_10-other_settings/remove-an-uninstalled-app-from-the-notification/6cb57f86-23fd-4261-8922-e49f344095e5?auth=1 for more information.
1. **Uncommanded led color changes in MIDI Fighter Twister Controller**. See [issue #178 for details](https://github.com/rsjaffe/MIDI2LR/issues/178).
1. **Horizontal perspective control switched with vertical for portrait photos.** This appears to be a Lightroom bug. See [issue #107 for details](https://github.com/rsjaffe/MIDI2LR/issues/107).
1. **Button needs to be pressed twice for the command to work.** MIDI2LR expects buttons to be in "toggle off" mode, where the button sends a 127 when pressed and a 0 when released. If you need to press a button twice to get an action, you need to reprogram the MIDI controller to the proper mode.
1. **Lightroom returns to basic adjustments when making other develop adjustments.** This happens when you are editing a photo that is synced to Lightroom Mobile and you make the other adjustments before the tracking delay has expired. [Tracking delay is adjustable in the Options Dialog under *Other*](https://github.com/rsjaffe/MIDI2LR/wiki/Plugin-Options-Dialog#tracking-delay). In other situations, the only way to stop this is to turn off GPU acceleration in Lightroom. This is a Lightroom bug.
1. **Lightroom opens Lens Corrections when making Transform Adjustments.** This is a Lightroom bug. It appears they forgot to reassign the controls to the correct bezel in the API. To work around this, open up the app options dialog, go to *Other*, check *Show status and activity* and uncheck *Reveal adjusted controls*. This way, Lightroom won't open up a panel when you adjust a control, but it will show the adjusted values on-screen in a translucent bezel.
1. **Controls not working for JPG pictures.** To fix this, open up a JPG picture in the Lightroom develop module. Go to plugin options, Limits. Then press *OK* on the dialog box. You should only have to do this once to fix for all photos. This is a MIDI2LR bug to be fixed in version 1.0.1.0.
1. **Application does not connect to Lightroom**. Check your firewall. MIDI2LR uses ports 58763 and 58764 on localhost (127.0.0.1) to communicate between the application and the plugin.
1. **The basic adjustments panel doesn't open when making contrast changes**. This is a Lightroom bug and has been reported to Adobe.