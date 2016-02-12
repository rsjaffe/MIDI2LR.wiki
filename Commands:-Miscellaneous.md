The table below lists the commands currently available in MIDI2LR for the **Misc** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked ※ are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

Note that the crop adjustments are affected by whether the aspect ratio is locked or not. If locked, adjustment of any side will affect the other sides as well, just as it does when you drag the rectangle in Lightroom.

"Toggle" controls turn on adjustment if it was off, off if it was on.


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

