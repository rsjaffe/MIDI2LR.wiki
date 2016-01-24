The table below lists the commands currently available in MIDI2LR for the **Effects** submenu. Controls marked *button* are intended to be used with a button or key, and unmarked controls are for faders or encoders. Actions marked **‽** are experimental: those actions are not documented in the Lightroom Software Development Kit (SDK), and may not always behave as expected.

| Effects |  |
| --------- | --------- |
| Enable/Disable Effects**‽** | Enable or disable effects. *button*  |
| Dehaze | Controls the amount of haze in a photograph. Drag to the right to remove haze; drag to the left to add haze. |
| Post Crop Vignette Amount | Negative values darken the corners of the photo. Positive values lighten the corners. |
| Post Crop Vignette Midpoint | Lower values apply the Amount adjustment to a larger area away from the corners. Higher values restrict the adjustment to an area closer to the corners. |
| Post Crop Vignette Feather | Lower values reduce softening between the vignette and the vignette’s surrounding pixels. Higher values increase the softening. |
| Post Crop Vignette Roundness | Lower values make the vignette effect more oval. Higher values make the vignette effect more circular. |
| Post Crop Vignette Style | Cycles through: **Highlight Priority** Enables highlight recovery but can lead to color shifts in darkened areas of a photo. Suitable for photos with bright image areas such as clipped specular highlights. **Color Priority** Minimizes color shifts in darkened areas of a photo but cannot perform highlight recovery. **Paint Overlay** Mixes the cropped image values with black or white pixels. Can result in a flat appearance. |
| Post Crop Vignette Highlight Contrast | (Highlight Priority and Color Priority only) Controls the degree of highlight contrast preserved when Amount is negative. Suitable for photos with small highlights, such as candles and lamps.  |
| Grain Amount | Controls the amount of grain applied to the image. Drag to the right to increase the amount. Set to zero to disable grain.  |
| Grain Size | Controls grain particle size. At sizes of 25 or greater, blue is added to make the effect look better with noise reduction.  |
| Grain Frequency | Controls the regularity of the grain. Drag to the left to make the grain more uniform; drag to the right to make the grain more uneven. |
| Reset Dehaze | Reset to default. *button* |
| Reset Post Crop Vignette Amount | Reset to default. *button* |
| Reset Post Crop Vignette Midpoint | Reset to default. *button* |
| Reset Post Crop Vignette Feather | Reset to default. *button* |
| Reset Post Crop Vignette Roundness | Reset to default. *button* |
| Reset Post Crop Vignette Style | Reset to default. *button* |
| Reset Post Crop Vignette Highlight Contrast | Reset to default. *button* |
| Reset Grain Amount | Reset to default. *button* |
| Reset Grain Size | Reset to default. *button* |
| Reset Grain Frequency | Reset to default. *button* |
