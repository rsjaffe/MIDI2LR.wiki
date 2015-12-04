## version 0.7.0
* Added selective copy/paste. Need to set paste options in [Set Options dialog](https://github.com/rsjaffe/MIDI2LR/wiki/Set-options-dialog) 
* Selectable auto-hide interval for app (press *settings* button on app to access this option: see image of Settings dialog below)
* Improved user interface on app
* Many internal code improvements

![Settings Dialog](http://rsjaffe.github.io/MIDI2LR/images/SettingsDialog.png)

## Version 0.6.0
* Added Options dialog in Lightroom (File -> Plugin Extras -> MIDI2LR Set Options
* Added paste presets
* Added user-modifiable ranges for Temperature and Tint adjustments (accessed from [Set Options dialog](https://github.com/rsjaffe/MIDI2LR/wiki/Set-options-dialog))

## Version 0.5.0
* Added copy/paste settings
* Significant Lua internal code improvememnts
* Temperature limit handling improved

## Version 0.4.3
* See wiki for new commands
* Refined button press handling to avoid double-pressing

## Version 0.4.2
* Significant increase in number of resets
* Added new commands
* Added increment/decrement last parameter

## Version 0.4.1
* Added individual parameter reset buttons
* Parameter updates are stored, and sent to MIDI controllers when switching profiles
* Added new commands
* Revised profile xml file to use Strings instead of command index for better compatibility

## Version 0.4.0
* Fixed bug with TableListBox elements being recycled
* Added ability to set a profile folder and switch between profiles
* Limited raw temperature values to 3000K-9000K

## Version 0.3.2
* Fixed how the parameter observer is updated when parameters change
* Added support for buttons which emit CC values of 1 instead of 127

## Version 0.3.1
* Added several more actions
* Added ability to enable/disable pickup mode

## Version 0.3.0
* Added default profile that is saved on exit/loaded on start
* Add color label actions
* Added relaying param changes to MIDI2LR, which then issues the appropriate CCs
* Added application autostarting from plugin (Windows only for now)


## Version 0.2.1
* Fixed tool selection bug when using mouse/keyboard
* Added check for latest ## Version

## Version 0.2
* Added support for Button actions
* Added support for MIDI Notes

## Version 0.1
* Initial release