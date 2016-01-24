
The table below lists the commands currently available in MIDI2LR for the **Lens Correction** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked **‽** are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

| Lens Correction |  |
| --------- | --------- |
| Enable/Disable All Lens Corrections**‽** | Enable or disable all lens corrections. *button*  |
| | **Basic Tab**  |
| Enable/Disable Profile Corrections**‽** | Automatic correction using a stored lens profile. |
| Enable/Disable Remove Chromatic Aberration**‽** | Automatically corrects blue-yellow and red-green fringes (lateral chromatic aberration). |
| Perspective Upright | Cycles through the upright modes: auto, level, vertical, full and off. **This is removed as of version 0.8.0**. See next rows for replacements |
| Perspective Upright Off | Upright mode off. *button* |
| Perspective Upright Auto | Balanced level, aspect ratio, and perspective corrections. *button* |
| Perspective Upright Level | Perspective corrections are weighted toward horizontal details. *button* |
| Perspective Upright Vertical | Perspective corrections are weighted toward vertical details and level corrections. *button* |
| Perspective Upright Full | Combination of full Level, Vertical, and Auto perspective corrections. *button* |
| Reset Perspective Upright | Reset to default. *button* |
| | **Profile Tab**  |
| Lens Profile Distortion Scale | The default value 100 applies 100% of the distortion correction in the profile. Values over 100 apply greater correction to the distortion; values under 100 apply less correction to the distortion. |
| Lens Profile Chromatic Aberration Scale | The default value 100 applies 100% of the chromatic aberration correction in the profile. Values over 100 apply greater correction to color fringing; values under 100 apply less correction to color fringing. |
| Lens Profile Vignetting Scale | The default value 100 applies 100% of the vignetting correction in the profile. Values over 100 apply greater correction to vignetting; values under 100 apply less correction to vignetting. |
| Reset Lens Profile Distortion Scale | Reset to default. *button* |
| Reset Lens Profile Chromatic Aberration Scale | Reset to default. *button* |
| Reset Lens Profile Vignetting Scale | Reset to default. *button* |
| | **Color Tab**  |
| Defringe Purple Amount | You can adjust the affected purple or green hue range using the Purple Hue and the Green Hue sliders. Drag either end-point control to expand or decrease the range of affected colors. Drag between the end point controls to move the hue range. The minimum space between end points is ten units. |
| Defringe Purple Hue Lo  |  |
| Defringe Purple Hue Hi|  |
| Defringe Green Amount  | You can adjust the affected purple or green hue range using the Purple Hue and the Green Hue sliders. Drag either end-point control to expand or decrease the range of affected colors. Drag between the end point controls to move the hue range. The minimum space between end points is ten units. The default spacing for the green sliders is narrow to protect green/yellow image colors, like foliage. |
| Defringe Green Hue Lo |  |
| Defringe Green Hue Hi |  |
| Reset Defringe Purple Amount | Reset to default. *button* |
| Reset Defringe Purple Hue Lo | Reset to default. *button* |
| Reset Defringe Purple Hue Hi | Reset to default. *button* |
| Reset Defringe Green Amount | Reset to default. *button* |
| Reset Defringe Green Hue Lo | Reset to default. *button* |
| Reset Defringe Green Hue Hi | Reset to default. *button* |
| | **Manual Tab**   |
| Lens Manual Distortion Amount | Drag to the right to correct barrel distortion and straighten lines that bend away from the center. Drag to the left to correct pincushion distortion and straighten lines that bend toward the center. |
| Perspective Vertical | Corrects perspective caused by tilting the camera up or down. Makes vertical lines appear parallel. |
| Perspective Horizontal | Corrects perspective caused by angling the camera left or right. Makes horizontal lines parallel. |
| Perspective Rotate | Corrects for camera tilt. Uses the center of the original, uncropped photo as the axis of rotation. |
| Perspective Scale | Adjusts the image scale up or down. Helps to remove empty areas caused by perspective corrections and distortions. Displays areas of the image that extend beyond the crop boundary. |
| Perspective Aspect | Adjusts the amount the image is stretched horizontally or vertically. |
| Lens Vignetting Amount**‽** | Sets the amount of lightening or darkening along the edges of an image. Corrects images that have darkened corners caused by lens faults or improper lens shading. |
| Lens Vignetting Midpoint**‽** | Specifies the width of area affected by the Amount slider. Specify a lower number to affect more of the image. Specify a higher number to restrict the effect to the edges of the image. |
| Reset Lens Manual Distortion Amount | Reset to default. *button* |
| Reset Perspective Vertical | Reset to default. *button* |
| Reset Perspective Horizontal | Reset to default. *button* |
| Reset Perspective Rotate | Reset to default. *button* |
| Reset Perspective Scale | Reset to default. *button* |
| Reset Perspective Aspect | Reset to default. *button* |
| Reset Lens Vignetting Amount**‽** | Reset to default. *button* |
| Reset Lens Vignetting Midpoint**‽** | Reset to default. *button*  |

