The table below lists the commands currently available in MIDI2LR for the **Detail** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked **‽** are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

| Detail |  |
| --------- | --------- |
| Enable/Disable Detail**‽** | Enable or disable noise reduction and sharpening. *button*  |
| Sharpness| Adjusts edge definition. Increase the Amount value to increase sharpening. A value of zero (0) turns off sharpening. In general, set Amount to a lower value for cleaner images. The adjustment locates pixels that differ from surrounding pixels based on the threshold you specify and increases the pixels’ contrast by the amount you specify. |
| Sharpen Radius| Adjusts the size of the details that sharpening is applied to. Photos with very fine details may need a lower radius setting. Photos with larger details may be able to use a larger radius. Using too large a radius generally results in unnatural-looking results. |
| Sharpen Detail| Adjusts how much high-frequency information is sharpened in the image and how much the sharpening process emphasizes edges. Lower settings primarily sharpen edges to remove blurring. Higher values are useful for making the textures in the image more pronounced. |
| Sharpen Edge Masking| Controls an edge mask. With a setting of zero (0), everything in the image receives the same amount of sharpening. With a setting of 100, sharpening is mostly restricted to those areas near the strongest edges. |
| Luminance Smoothing| Reduces luminance noise. |
| Luminance Noise Reduction Detail| Controls the luminance noise threshold. Useful for very noisy photos. Higher values preserve more detail but may produce noisier results. Lower values produce cleaner results but may also remove some detail. |
| Luminance Noise Reduction Contrast| Controls luminance contrast. Useful for very noisy photos. Higher values preserve contrast but may produce noisy blotches or mottling. Lower values produce smoother results but may also have less contrast. |
| Color Noise Reduction| Reduces color noise. |
| Color Noise Reduction Detail| Controls the color noise threshold. Higher values protect thin, detailed color edges but may result in color speckling. Lower values remove color speckles but may result in color bleeding. |
| Color Noise Reduction Smoothness| Increasing this can prevent artifacts especially in the lower frequencies. |
| Reset Sharpness| Reset to default. *button*  |
| Reset Sharpen Radius| Reset to default. *button*   |
| Reset Sharpen Detail| Reset to default. *button* |
| Reset Sharpen Edge Masking| Reset to default. *button* |
| Reset Luminance Smoothing| Reset to default. *button* |
| Reset Luminance Noise Reduction Detail| Reset to default. *button* |
| Reset Luminance Noise Reduction Contrast|  Reset to default. *button* |
| Reset Color Noise Reduction| Reset to default. *button* |
| Reset Color Noise Reduction Detail| Reset to default. *button* |
| Reset Color Noise Reduction Smoothness| Reset to default. *button* |
