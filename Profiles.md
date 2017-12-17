The MIDI2LR application uses profiles to map MIDI commands to LR commands. At the top of the application, the two buttons labeled *Load* and *Save* are how you manually load and save these mapping profiles. Near the bottom of the application, just above the *Remove selected row* button, is the name of the currently-loaded profile. Once you have a control mapping you like, save it to a profile file so that you can use it the next time you run MIDI2LR. Each different profile file can represent a different profile you would load for a specific purpose.

Note that when starting MIDI2LR, it loads the first one in alphabetical order in the directory, so be sure to make your default profile lowest in order (like _aaa.xml_).

<img src="http://rsjaffe.github.io/MIDI2LR/images/app.png" /> 

MIDI2LR allows you to switch profiles, which is very useful, as Lightroom has many more commands and sliders that does any MIDI controller. So if you want to use your sliders for the color mixer panel, you can have a profile for the color mixer panel that assigns sliders to those controls, but another default profile that you use for general develop corrections.

Each person will have their own preferred sets of controls, but as you develop your "favorite profiles", please consider sharing them with us (posting on the [MIDI2LR discussion group](https://groups.google.com/forum/#!forum/midi2lr) so we can all benefit.

Profile switching is triggered by one of three different types of events:

1. You press a button assigned to a profile action, such as *Profile 1*.
1. You change to a different module or develop tool, either through an action on your MIDI controller, or directly in Lightroom.
1. You change to a different develop panel by pressing a button or adjusting a value on your MIDI controller. Lightroom doesn't provide information about which panel is currently active, so the application will not be able to detect any changes you make directly in Lightroom.

## Cautions

Be careful when setting profiles. For example, if you have a basic develop profile that includes a knob affecting one of the color mixer values, and you have a color mixer profile that assigns that knob to a different function, as you turn that knob, it first will be using the basic develop profile assignment but then will switch *while you are turning it* to the color mixer profile assignment. Profile changes caused by buttons shouldn't be a problem.

All profiles must be in the same directory. Ideally, this would be a directory that doesn't have other .xml files, as the auto-complete function in the Options dialog box picks up all .xml files in the directory, and would give you more choices than you need.

In the develop module, switching from a specialized profile (e.g., color mixer profile) to a profile assigned to the develop module will not occur unless you leave the module and return to it. The application cannot guess when you are finished with the specialized profile. The best way to manage this is, if you are using specialized profiles, to assign the general develop module to all the develop panels and tools that don't have special profiles. That way, when you switch panels or switch tools, the general profile gets loaded. Don't worry about repetitive loading of the same profile: the program keeps track of the active profile file name, and won't reload it unless necessary.

## Profile assignments

MIDI2LR understand the following situations in Lightroom, and you can assign a profile to one or more of these.

| Change to Module | Change to Develop Tool | Change to Develop Panel | MIDI2LR Profile Command |
| --------  | ----------------  | -----------------  | ---------- |
| Book      | Brush Adjustments | Basic Adjustments  | Profile 1  |
| Develop   | Crop              | Camera Calibration | Profile 2  |
| Library   | Dust              | Color Adjustments  | Profile 3  |
| Map       | Graduated Filter  | Detail             | Profile 4  |
| Print     | Loupe             | Effects            | Profile 5  |
| Slideshow | Radial Filter     | Lens Corrections   | Profile 6  |
| Web       | Red-Eye           | Split Toning       | Profile 7  |
|           |                   | Tone Curve         | Profile 8  |
|           |                   |                    | Profile 9  |
|           |                   |                    | Profile 10 |

