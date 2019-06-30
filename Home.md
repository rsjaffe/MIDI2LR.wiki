## On this Page
[Prerequisites](#prerequisites) | [Support](#support) | [Installation](#installation) | [Instructions](#instructions) | [Updating from a Previous Version](#updating-from-a-previous-version) | [Faq/Known Issues](#faqknown-issues)

# Prerequisites
1. Lightroom 6+ or Lightroom CC Classic
2. Any compatible USB MIDI controller (e.g. Korg nanoKONTROL, behringer BCF2000). See https://goo.gl/Ev6S8R for a list of known compatible and incompatible controllers.
3. Windows 7+ or MacOS 10.12+

# Support
Use the [MIDI2LR discussion forum](https://groups.google.com/forum/#!forum/midi2lr) for support. If MIDI2LR appears to be functioning incorrectly, include the contents of the *MIDI2LRinfo.txt* file and the log file (*MIDI2LR.log*) in your message. These files are found in %AppData%\MIDI2LR (for Windows users) or ~/Library/Logs/MIDI2LR (MacOS users).

# Installation
1. Download the installer and run it. The default directory chosen by the installer should work for most users.
3. In Lightroom, add the MIDI2LR plugin by going to File⇢Plugin-Manager⇢Add and navigating to and selecting the MIDI2LR.lrplugin folder.
4. The MIDI2LR application should automatically launch. If it is closed, it can be launched by going to File⇢Plug-in Extras⇢Start MIDI2LR
5. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings.
6. If you want to stop sending messages to Lightroom while setting up the application, press the *Halt sending to Lightroom* button at the bottom of the application. The connection indicator will turn yellow while the connection is halted. Press the button again to restart communications.
7. In MacOS Mojave or later there is an additional step to enable keystrokes to be sent from MIDI2LR to Lightroom. If you are using MIDI2LR Version 3 or later, you will see the following prompt the first time you attempt to send a key to Lightroom: ![Application permission request](http://rsjaffe.github.io/MIDI2LR/images/MacAppRequest.png) Open the Security & Privacy tab in System Preferences, and enable MIDI2LR: ![Application permission request](http://rsjaffe.github.io/MIDI2LR/images/MacPriv.png)
If you need more details, <a href="http://regex.info/blog/lightroom-goodies/plugin-installation" target="_blank">Jeffrey Friedl has extensive generic plugin installation instructions</a>.

# Instructions
The rest of this wiki has details about the various software features. [There are many instructional Youtube videos uploaded by users](https://www.youtube.com/results?search_query=MIDI2LR). [And the MIDI2LR group is a great place for support](https://groups.google.com/forum/#!forum/midi2lr).

# Updating From a Previous Version
1. Close the MIDI2LR application if running
2. Exit Lightroom (it hangs on to the old plugin if it's still running).
4. Download and run the installer, installing the plugin into the same directory as your old version.
5. Start Lightroom

# FAQ/Known Issues
1. **Lightroom 7.3 opens up Effects Panel when Dehaze slider adjusted.** This happens when *Reveal adjusted panel* is checked. This is a Lightroom bug.
1. **Lightroom 7.3 clears all settings that weren't specified in a develop preset.** This happens when you apply a develop preset. This is a Lightroom bug. It is fixed in 7.4.
1. **Lightroom returns to basic adjustments when making other develop adjustments.** This happens when you are editing a photo that is synced to Lightroom Mobile and you make the other adjustments before the tracking delay has expired. [Tracking delay is adjustable in the Options Dialog under *Other*](https://github.com/rsjaffe/MIDI2LR/wiki/Plugin-Options-Dialog#tracking-delay). In other situations, the only way to stop this is to turn off GPU acceleration in Lightroom. This is a Lightroom bug.
1. **Lightroom opens Lens Corrections when making Transform Adjustments.** This is a Lightroom bug. It appears they forgot to reassign the controls to the correct panel in the API. To work around this, open up the app options dialog, go to *Other*, check *Show status and activity* and uncheck *Reveal adjusted controls*. This way, Lightroom won't open up a panel when you adjust a control, but it will show the adjusted values on-screen in a translucent bezel.
1. **The effects adjustments panel opens when making dehaze changes in Lightroom Classic version 7.3**. This is a Lightroom bug and has been reported to Adobe.
1. **The basic adjustments panel doesn't open when making contrast changes**. This is a Lightroom bug and has been reported to Adobe.
1. **Horizontal perspective control switched with vertical for portrait photos.** This appears to be a Lightroom bug. See [issue #107 for details](https://github.com/rsjaffe/MIDI2LR/issues/107).
1. Pressing the **Alt (Option) key doesn't change the display while moving a slider in MIDI2LR**. The Alt (Option) key is used with several different sliders to show an optional display that highlights what is being changed. This key is ignored when moving the slider in MIDI2LR. This is a Lightroom bug.
1. **Lightroom doesn't read keyboard shortcuts or app crashes when sending shortcut.** When using Lightroom with a keyboard that does not match the Lightroom language setting, some keyboard shortcuts send by MIDI2LR may be ignored by Lightroom. For example the \ (backslash) shortcut for *Before/After* does not function with a German-language keyboard if Lightroom is set to use English. For Lightroom with English setting this can be fixed by creating a *TranslatedStrings_Lr_en_US.txt* resource file to change the keyboard shortcuts. For more information see: https://www.lightroomqueen.com/custom-keyboard-shortcuts/.
1. **App can't connect to Lightroom**. Before trying to debug this, check your Lightroom version. MIDI2LR only runs on Lightroom 6/CC or later. Then, check your firewall. MIDI2LR uses ports 58763 and 58764 on localhost (127.0.0.1) to communicate between the application and the plugin.
1. **Motorized faders stop working** after upgrading MIDI2LR. Closing the MIDI2LR app then restarting Lightroom should fix this. This is a Lightroom issue.
2. **Motorized faders move slightly when new picture selected**. This appears to be due to the effect of rounding off the values, and so far I have been unable to stop that from happening.
3. Remember to **save your mappings in the app**. Any settings you make on the Options dialog are automatically saved by Lightroom. However, the button/knob mapping is managed by the app, so you need to hit the *Save* button in the app to save them.
1. **Error Assertion failed: err == noErr**. This will occur in OSX if the app does not have execution privilege for the user. A quick fix is to, in Terminal do `chmod +x "MIDI2LR.lrplugin/MIDI2LR.app/Contents/MacOS/MIDI2LR"`. If you encounter this, please [open up an issue](https://groups.google.com/forum/#!forum/midi2lr) to notify me so I can fix the distribution files.
1. **Button needs to be pressed twice for the command to work.** MIDI2LR expects buttons to be in "toggle off" mode, where the button sends a 127 when pressed and a 0 when released. If you need to press a button twice to get an action, you need to reprogram the MIDI controller to the proper mode.