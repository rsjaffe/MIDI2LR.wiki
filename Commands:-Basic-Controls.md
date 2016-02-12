The table below lists the commands currently available in MIDI2LR for the **Basic Controls** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked ※ are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

*Note*: The treatment control (Color, Black & White) is located on the MIDI2LR [HSL Color B&W menu](https://github.com/rsjaffe/MIDI2LR/wiki/Commands:-HSL---Color---B&W).

| Basic | |
| ----- | -------|
| White Balance As Shot※ | Use Temperature and Tint as determined by camera. *button* |
| White Balance Auto※ | Have Lightroom determine Temperature and Tint. *button* |
| White Balance Cloudy※ | Use cloudy white balance. *button* |
| White Balance Daylight※ | Use daylight white balance. *button* |
| White Balance Flash※ | Use flash white balance. *button* |
| White Balance Fluorescent※ | Use fluorescent white balance. *button* |
| White Balance Shade※ | Use shade white balance. *button* |
| White Balance Tungsten※ | Use tungsten white balance. *button* |
| Temperature | Fine-tunes the white balance using the Kelvin color temperature scale. Move the slider to the left to make the photo appear cooler, and right to warm the photo colors. |
| Tint | Fine-tunes the white balance to compensate for a green or magenta tint. Move the slider to the left (negative values) to add green to the photo; move it to the right (positive values) to add magenta. |
| Exposure | Sets the overall image brightness. Adjust the slider until the photo looks good and the image is the desired brightness. |
| Contrast | Increases or decreases image contrast, mainly affecting midtones. When you increase contrast, the middle-to-dark image areas become darker, and the middle-to-light image areas become lighter. The image tones are inversely affected as you decrease contrast. |
| Highlights (Highlight Recovery in PV2003 and PV2010) | Adjusts bright image areas. Drag to the left to darken highlights and recover “blown out” highlight details. Drag to the right to brighten highlights while minimizing clipping.<br /><br />In PV2003 and PV2010, controls recovery and reduces the tones of extreme highlights and attempts to recover highlight detail lost because of camera overexposure. Lightroom can recover detail in raw image files if one or two channels are clipped. |
| Brightness | Adjusts image brightness, mainly affecting midtones. Adjust Brightness after setting Exposure, Recovery, and Blacks sliders. Large brightness adjustments can affect shadow or highlight clipping, so you may want to readjust the Exposure, Recovery, or Blacks slider after adjusting brightness. No effect unless in PV2003 or PV2010) |
| Shadows (Fill Light in PV2003 and PV2010) | Adjusts dark image areas. Drag to the left to darken shadows while minimizing clipping. Drag to the right to brighten shadows and recover shadow details.<br /><br />In PV2003 and PV2010, controls Fill Light, and lightens shadow to reveal more detail while maintaining blacks. Take care not to over apply the setting and reveal image noise. |
| Whites (no effect in PV2003 and PV2010) | Adjusts white clipping. Drag to the left to reduce clipping in highlights. Drag to the right to increase highlight clipping. |
| Blacks | Specifies which image values map to black. Moving the slider to the right increases the areas that become black, sometimes creating the impression of increased image contrast. The greatest effect is in the shadows, with much less change in the midtones and highlights. |
| Clarity | Adds depth to an image by increasing local contrast. When using this setting, it is best to zoom in to 100% or greater. |
| Vibrance | Adjusts the saturation so that clipping is minimized as colors approach full saturation, changing the saturation of all lower-saturated colors with less effect on the higher-saturated colors. Vibrance also prevents skin tones from becoming over saturated. |
| Saturation | Adjusts the saturation of all image colors equally from -100 (monochrome) to +100 (double the saturation). |
| Reset Temperature | Reset to default. *button* |
| Reset Tint | Reset to default. *button* |
| Reset Exposure | Reset to default. *button* |
| Reset Contrast | Reset to default. *button* |
| Reset Highlights | Reset to default. *button* |
| Reset Shadows | Reset to default. *button* |
| Reset Whites | Reset to default. *button* |
| Reset Blacks | Reset to default. *button* |
| Reset Clarity | Reset to default. *button* |
| Reset Vibrance | Reset to default. *button* |
| Reset Saturation | Reset to default. *button* |


