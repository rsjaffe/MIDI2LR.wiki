Step 1: Follow the instructions at [Set Options dialog](https://github.com/rsjaffe/MIDI2LR/wiki/Set-options-dialog). This assigns preset numbers to selected presets.

Step 2: In the app, assign the preset numbers to buttons.

It has to be set up in two steps, as the app doesn't know what presets you have. When you press a button assigned to Preset 1, all the app does is send the code Preset1 to the plugin. The plugin then looks up which preset you've assigned to slot 1, and applies that.

Remember to save your new mapping in MIDI2LR.

Presets are saved by reference. So if you edit a preset, MIDI2LR will use the newest definition. Also, if you delete a preset, MIDI2LR will not be able to use it any more. 