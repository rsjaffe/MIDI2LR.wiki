The table below lists the commands currently available in MIDI2LR for the **Misc** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked **‽** are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

Note that the crop adjustments are affected by whether the aspect ratio is locked or not. If locked, adjustment of any side will affect the other sides as well, just as it does when you drag the rectangle in Lightroom.

"Toggle" controls turn on adjustment if it was off, off if it was on.


| Misc |  |
| --------- | --------- |
| Zoom In Large Step | *button* |
| Zoom In Small Step | *button* |
| Zoom Out Small Step | *button* |
| Zoom Out Large Step | *button* |
| Toggle Zoom Off/On | *button* |
| Crop Angle**‽** | Rotate crop rectangle. This control is constrained to picture boundaries even when "constrain to image" is not selected. It also causes the aspect ratio of the crop to change. It may be better to use the [Perspective Rotate in the Lens Corrections](https://github.com/rsjaffe/MIDI2LR/wiki/Commands:-Lens-Correction) set of actions. |
| Crop Bottom**‽** | Adjust bottom of crop rectangle |
| Crop Left**‽** | Adjust left side of crop rectangle |
| Crop Right**‽** | Adjust right side of crop rectangle |
| Crop Top**‽** | Adjust top of crop rectangle |
| Reset Crop | Reset the crop angle and frame for the current photo. *button* |
| Enable/Disable Radial Filter**‽**  | Enable or disable radial filter. *button*  |
| Enable/Disable Graduated Filter**‽** | Enable or disable graduated filter. *button*  |
| Enable/Disable Brush Adjustments**‽** | Enable or disable brush adjustments. *button*  |
| Enable/Disable Red-Eye**‽** | Enable or disable red eye correction. *button*  |
| Enable/Disable Spot Removal**‽** | Enable or disable spot removal. *button*  |
| Reset Radial Filter | Delete radial filter. *button*  |
| Reset Graduated Filter | Delete graduated filter. *button*  |
| Reset Brush Adjustments | Delete brush adjustments. *button*  |
| Reset Red-Eye | Delete red eye correction. *button*  |
| Reset Spot Removal | Delete spot removal. *button*  |

