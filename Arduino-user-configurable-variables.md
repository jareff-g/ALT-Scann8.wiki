# Variables that can (and must) be tuned by the user to match their specific scanner
Same as in the original version of T-Scann 8 software, and since no two scanners ar eexactly the same, there are a number of variables that should be tuned for each specific scanner. The more important ones are listed below.
- UVLedBrightness: (Vled in original T-Scann 8 SW) Brightness UV led, may need to be changed depending on LED type
- PerforationThresholdLevelR8/S8: (perfLevel in T-Scann 8) Brightness level reported by phototransistor to detect the film perforation
- MinFrameStepsR8/S8: (WstepS in T-Scann 8): Minimum number of steps the motor needs to advance before considering a new frame can be detected

__Warning__: For the variables concerning perforation detection, you will need to use Arduino IDE Serial plotter. In ALT-Scann 8 Arduino serial communication is disabled by default, no no graph will be plotted. In order to enable it you must set variable 'DebugState' to 'PT_Level' (the other two options require Serial Monitor to be opened in Arduino IDE, and are intended to provide debug info only useful during development).

__Update 1st Dec 2022__: PerforationThresholdLevel and MinFrameSteps can now be set from ALT-Scann8 user interface (in expert mode only). They are also stored in the configuration file (separately per film type, R8 and S8) so that they persist between sessions. The third variable referred above (UVLedBrightness) has not been included in this change since in my personal experience it does not need to be changed and, if it does, it would be a one-time operation.
