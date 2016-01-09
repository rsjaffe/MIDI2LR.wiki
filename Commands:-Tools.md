The table below lists the commands currently available in MIDI2LR for the **Misc** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked **^** are experimental. The function is not documented in the Lightroom Software Development Kit (SDK), and may not always function as expected.

Note that the crop adjustments are affected by whether the aspect ratio is locked or not. If locked, adjustment of any side will affect the other sides as well, just as it does when you drag the rectangle in Lightroom.

"Toggle" controls turn on adjustment if it was off, off if it was on.


| Misc |  |
| --------- | --------- |
| Zoom In Large Step | *button* |
| Zoom In Small Step | *button* |
| Zoom Out Small Step | *button* |
| Zoom Out Large Step | *button* |
| Toggle Zoom Off/On | *button* |
| Crop Angle^ | Rotate crop rectangle. This control is constrained to picture boundaries even when "constrain to image" is not selected. It also causes the aspect ratio of the crop to change. It may be better to use the [Perspective Rotate in the Lens Corrections](https://github.com/rsjaffe/MIDI2LR/wiki/Commands:-Lens-Correction) set of actions. |
| Crop Bottom^ | Adjust bottom of crop rectangle |
| Crop Left^ | Adjust left side of crop rectangle |
| Crop Right^ | Adjust right side of crop rectangle |
| Crop Top^ | Adjust top of crop rectangle |
| Reset Crop | Reset the crop angle and frame for the current photo. *button* |
| Enable/Disable Circular Gradient-Based Corrections^ (will be Toggle Radial Filter in future versions) | Enable or disable radial filter. *button*  |
| Enable/Disable Gradient-Based Corrections^ (will be Toggle Graduated Filter in future versions) | Enable or disable graduated filter. *button*  |
| Enable/Disable Grayscale Mix^ | Enable or disable black and white mix. *button*  |
| Enable/Disable Paint-Based Corrections^ (will be Toggle Brush Adjustments in future versions) | Enable or disable brush adjustments. *button*  |
| Enable/Disable Red-Eye^ | Enable or disable red eye correction. *button*  |
| Enable/Disable Retouch^ (will be Toggle Spot Removal in future versions) | Enable or disable spot removal. *button*  |
| Reset Circular Gradient-Based Corrections | Delete radial filter. *button*  |
| Reset Gradient-Based Corrections | Delete graduated filter. *button*  |
| Reset Paint-Based Corrections | Delete brush adjustments. *button*  |
| Reset Red-Eye | Delete red eye correction. *button*  |
| Reset Retouch | Delete spot removal. *button*  |

