The table below lists the commands currently available in MIDI2LR for the **Misc** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked ※ are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

Note that the crop adjustments are affected by whether the aspect ratio is locked or not. If locked, adjustment of any side will affect the other sides as well, just as it does when you drag the rectangle in Lightroom.

"Toggle" controls turn on adjustment if it was off, off if it was on.

###Key Strokes

Commands sending keystrokes to Lightroom are currently all in the Misc submenu. All commands from *Increase Grid Size* on send key strokes, and their use should be considered experimental, as this is the first release with that functionality. Please note that the key stroke sent is listed in the description. If you do not see a function here you want, please [open an issue](https://github.com/rsjaffe/MIDI2LR/issues) and I'll look to add it. I won't be added keystroke commands that duplicate commands already in MIDI2LR, as the commands already in the program directly interact with Lightroom, instead of sending keys, and are therefor more reliable and more likely to work cross-platforms.

OS X users do not have access to the keystroke commands unless they [follow the instructions in the release notes for version 0.9.8](https://github.com/rsjaffe/MIDI2LR/wiki/Version-History). I have received insufficient feedback from OS X users to know whether the Program works reliably with Lightroom in OS X, as the C++ code for OS X is completely different from that for WIndows. Please read the release notes if you have OS X, and help us get keystrokes working by following the directions and submitting feedback. Thanks.


| Misc |  |
| --------- | --------- |
| Zoom In | *button* |
| Zoom In Some | *button* |
| Zoom Out Some | *button* |
| Zoom Out | *button* |
| Enable/Disable Zoom | *button* |
| Straighten Angle | Rotate crop angle. Moves angle in crop tool panel from -45 to 45. |
| Crop Angle※ | Use *Straighten Angle* (above) instead. This control remains listed as a legacy item. Rotate crop rectangle. This control is constrained to picture boundaries even when “constrain to image” is not selected. It also causes the aspect ratio of the crop to change. |
| Crop - Bottom※ | Adjust bottom of crop rectangle. |
| Crop - Left※ | Adjust left side of crop rectangle. |
| Crop - Right※ | Adjust right side of crop rectangle. |
| Crop - Top※ | Adjust top of crop rectangle. |
| Reset Crop | Reset the crop angle and frame for the current photo. *button* |
| Reset Straighten Angle | Reset crop angle. *button* |
| Increase Grid Size | Increase grid size (**=**). *button* |
| Decrease Grid Size | Decrease grid size (**-**). *button* |
| Show/Hide Toolbar | Show/Hide toolbar (**t**). *button* |
| Show/Hide Side Panels | Show/Hide side panels (**tab**). *button* |
| Show/Hide All Panels | Show/Hide all panels (**shift tab**). *button* |
| Select All | Select all photos (**control/command a**). *button* |
| Select None | Select no photos (**control/command d**). *button* |
| Select Only Active Photo | Select active photo only (**control/command shift d**). *button* |
| Deselect Active Photo | Deselect active photo (**shift d**). *button* |
| Select Flagged Photos | Select flagged photos (**control/command alt/option a**). *button* |
| Deselect Unflagged Photos | Deselect unflagged photos (**control/command alt/option shift d**). *button* |
| Previous Selected Photo | Go to previous selected photo (**control/command cursor left**). *button* |
| Next Selected Photo | Go to next selected photo (**control/command cursor right**). *button* |
| Go Normal Mode | Go normal mode (**control/command alt/option f**). *button* |
| Full Screen Hide Panels | Full screen hide panels (**control/command shift f**). *button* |
| Full Screen Preview | Full screen preview (**f**). *button* |
| Cycle Lights Out | Cycle lights out (**l**). *button* |
| Go Lights Out Dim | Go lights out dim (**control/command shift l**). *button* |
| Add To Quick Collection | Add to quick collection (**b**). *button* |
| Add to Quick Collection/Next | Add to quick collection, go to next photo (**shift b**). *button* |
| Show Quick Collection | Show quick collection (**control/command b**). *button* |
| Save Quick Collection... | Save quick collection (**control/command alt/option b**). *button* |
| Clear Quick Collection | Clear quick collection (**control/command shift b**). *button* |
| Target Quick Collection | Set quick collection as the target collection (**control/command alt/option shift b**). *button* |
| Stack Photos | Group into stack (**control/command g**). *button* |
| Unstack Photos | Unstack (**control/command shift g**). *button* |
| Toggle Stack | Collapse/Expand stack (**s**). *button* |
| Move to Stack Top | Move to top of stack (**shift s**). *button* |
| Move Up in Stack | Move up in stack (**shift [**). *button* |
| Move Down in Stack | Move down in stack (**shift ]**). *button* |
| Rotate Left | Rotate left (**control/command [**). *button* |
| Rotate Right | Rotate right (**control command ]**). *button* |
| Delete | Delete photo (**delete**). *button* |
| Delete Rejected | Delete rejected photos (**control/command delete**). *button* |
| Remove from Catalog | Remove photo from catalog (**alt/option delete**). *button* |
| Trash Photo | Remove and trash photo (**control/command alt/option shift delete**). *button* |
| Paste From Previous | Paste settings from previous (**control/command alt/option v**). *button* |
| Match Exposures | Match exposures (**control/command alt/option shift m**). *button* |
| Before/After | Show before and after (**\**). *button* |
| Auto Tone | Auto tone (**control/command u**). *button* |
| Show Clipping | Show clipping (**j**). *button* |
| Increase Size | Increase Spot or Brush size (**]**). *button* |
| Decrease Size | Decrease Spot or Brush size (**[**). *button* |
| Increase Feathering | Increase brush feathering (**shift ]**). *button* |
| Decrease Feathering | Decrease brush feathering (**shift [**). *button* |
| HDR... | Merge to HDR with Dialog (**control/command h**). *button* |
| HDR | Merge to HDR, skip dialog (**control/command shift h**). *button* |
| Panorama... | Merge to Panorama with dialog (**control/command m**). *button* |
| Panorama | Merge to Panorama, skip dialog (**control/command shift m**). *button* |
| Edit in Photoshop | Edit in Photoshop (**control/command e**). *button* |
| Edit in Other | Edit in Other Application (**control/command alt/option e**). *button* |
