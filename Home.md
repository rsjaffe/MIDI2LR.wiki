## On this Page
[Prerequisites](#prerequisites) | [Support](#support) | [Installation](#installation) | [Instructions](#instructions) | [Updating from a Previous Version](#updating-from-a-previous-version) | [Faq/Known Issues](#faqknown-issues)

# Prerequisites
1. Lightroom 6+ or Lightroom CC Classic. **Version 4 requires Lightroom 10 Classic, version 5 Lightroom 11 Classic: use version 3 for earlier versions of Lightroom**.
2. Any compatible USB MIDI controller (e.g. Korg nanoKONTROL, behringer BCF2000). See https://goo.gl/Ev6S8R for a list of known compatible and incompatible controllers.
3. Windows 7+ or MacOS 10.12+. Versions 4 and above require Windows 10, Windows Server 2016 or later, or MacOS 10.14+.

# Support
Use the [MIDI2LR discussion forum](https://github.com/rsjaffe/MIDI2LR/discussions) for support. If MIDI2LR appears to be functioning incorrectly, include the contents of the log file (*MIDI2LR.log*) in your message. This file is found in %AppData%\MIDI2LR (for Windows users) or ~/Library/Logs/MIDI2LR (MacOS users).

# Installation
1. [Download the installer](/rsjaffe/MIDI2LR/releases/latest) and run it. The default directory chosen by the installer should work for most users.
3. In Lightroom, add the MIDI2LR plugin by going to File⇢Plugin-Manager⇢Add and navigating to and selecting the MIDI2LR.lrplugin folder. If you need more details, <a href="http://regex.info/blog/lightroom-goodies/plugin-installation" target="_blank">Jeffrey Friedl has extensive generic plugin installation instructions</a>.
4. The MIDI2LR application should automatically launch the next time you start Lightroom.
5. Moving any controllers will populate the mapping table and allow you to set functions. You can also save/load mappings. See the [list of commands](https://github.com/rsjaffe/MIDI2LR/wiki/Commands) for all the functions you can set and usage notes.
6. If you want to stop sending messages to Lightroom while setting up the application, press the *Halt sending to Lightroom* button at the bottom of the application. The connection indicator will turn yellow while the connection is halted. Press the button again to restart communications.
7. In MacOS Mojave or later there is an additional step to enable keystrokes to be sent from MIDI2LR to Lightroom. If you are using MIDI2LR Version 3 or later, you will see the following prompt the first time you attempt to send a key to Lightroom: ![Application permission request](http://rsjaffe.github.io/MIDI2LR/images/MacAppRequest.png) Open the Security & Privacy tab in System Preferences, and enable MIDI2LR: ![Application permission request](http://rsjaffe.github.io/MIDI2LR/images/MacPriv.png)


# Instructions
The rest of this wiki has details about the various software features. [There are many instructional YouTube videos uploaded by users](https://www.youtube.com/results?search_query=MIDI2LR). And [the MIDI2LR group is a great place for support](https://github.com/rsjaffe/MIDI2LR/discussions).

# Updating From a Previous Version
1. Exit Lightroom (it hangs on to the old plugin if it's still running).
4. Download and run the installer, installing the plugin into the same directory as your old version.
5. Start Lightroom

# FAQ/Known Issues
1. **MacOS ARM machines: crash on closing, problems synchronizing contoller.** Currently, MIDI2LR crashes when the application closes. This does not affect functionality. Cause is under investigation. Currently, MIDI2LR doesn't send signals to controller to synchronize it when pictures change. Cause is under investigation, appears to be 3rd party code problem.
1. **After update, keyboard shortcuts don't work or crash application (MacOS only).** This appears to be some weird MacOS issue. To fix, open the Security & Privacy tab in System Preferences, and delete MIDI2LR from the accessibility section. Then, next time running MIDI2LR, re-allow shortcuts as described above in the last step of Installation Instructions.
1. **Lightroom returns to basic adjustments when making other develop adjustments.** This happens when you are editing a photo that is synced to Lightroom Mobile and you make the other adjustments before the tracking delay has expired. [Tracking delay is adjustable in the Options Dialog under *Other*](https://github.com/rsjaffe/MIDI2LR/wiki/Plugin-Options-Dialog#tracking-delay). In other situations, the only way to stop this is to turn off GPU acceleration in Lightroom. This is a Lightroom bug.
1. **Horizontal perspective control switched with vertical for portrait photos.** This appears to be a Lightroom bug. See [issue #107 for details](https://github.com/rsjaffe/MIDI2LR/issues/107).
1. **Lightroom sometimes responds very slowly to control changes.** This may happen after starting/stopping Lightroom several times. The only fix I know is to reboot the computer. This appears to be a Lightroom bug.
1. Pressing the **Alt (Option) key doesn't change the display while moving a slider in MIDI2LR**. The Alt (Option) key is used with several different sliders to show an optional display that highlights what is being changed. This key is ignored when moving the slider in MIDI2LR. This is a Lightroom bug.
1. **App can't connect to Lightroom**. Before trying to debug this, check your Lightroom version. MIDI2LR only runs on Lightroom 6/CC or later. Then, check your firewall. MIDI2LR uses ports 58763 and 58764 on localhost (127.0.0.1) to communicate between the application and the plugin.
1. **Motorized faders stop working** after upgrading MIDI2LR. Closing the MIDI2LR app then restarting Lightroom should fix this. This is a Lightroom issue.
2. **Motorized faders move slightly when new picture selected**. This appears to be due to the effect of rounding off the values, and so far I have been unable to stop that from happening.
1. **Error Assertion failed: err == noErr**. This will occur in OSX if the app does not have execution privilege for the user. A quick fix is to, in Terminal do `chmod +x "MIDI2LR.lrplugin/MIDI2LR.app/Contents/MacOS/MIDI2LR"`. If you encounter this, please [open up an issue](https://github.com/rsjaffe/MIDI2LR/issues) to notify me so I can fix the distribution files.
1. **Button needs to be pressed twice for the command to work.** MIDI2LR expects buttons to be in "toggle off" mode, where the button sends a 127 when pressed and a 0 when released. If you need to press a button twice to get an action, you need to reprogram the MIDI controller to the proper mode.