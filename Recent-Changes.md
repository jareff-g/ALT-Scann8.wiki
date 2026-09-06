* Update (6th September 2026): ALT-Scann 1.20.13, Arduino 1.1.12
  * Fixed a bug where dynamic max/min PT level values converged too rapidly, preventing the fine-tune calculation from operating within a sufficient margin. Convergence speed has been reduced, restoring expected behavior.
  * Historical Note / Regression Details:
    * Root Cause: Auto-centering instability (GetLevelPT()) was introduced in v1.0.6 ("More reactive PT automatic threshold", commit 6fdc09c). That commit increased the convergence rate to -5 / +15, causing rapid signal amplitude decay and maxing out the Fine Tune threshold.
    * Fix: Resolved in v1.1.13 by lowering the convergence rate to -1 / +3 and stabilizing the Python re-evaluation window (auto_fine_tune_wait).
    * Known Trade-off: Commit 6fdc09c originally addressed edge cases involving overexposed/transparent film around sprocket holes. These edge cases may temporarily regress. However, prioritizing stable baseline performance over extreme edge cases was necessary. A conflict-free fix for overexposed film will be investigated in a future update.
* Update 6th September 2026: ALT-Scann 1.20.13, Arduino 1.1.12
  * Dynamic max/min pt level values were converging too fast, so that the fine tune calculation doid not have enough margin to operate. Slowed down convergence, and now it works as expected.
  * **Historical Note / Regression:**: The instability in auto-centering (`GetLevelPT()`) was introduced in version **v1.0.6** ("More reactive PT automatic threshold") via commit [`6fdc09c`](https://[github.com/jareff-g/ALT-Scann8/commit/6fdc09ca7dc213ece4241b7fdfe950ca7e9b5a22). That change accelerated the dynamic convergence rate to `-5` / `+15`, causing the signal amplitude to decay too rapidly and maxing out the `Fine Tune` threshold. This has been resolved in v1.1.13 by setting the convergence rate to `-1` / `+3` and stabilizing the re-evaluation window in Python (`auto_fine_tune_wait`).
    * The purpose of that change was to better handle cases where the film around the sprocket hole was overexposed (transparent), so those cases might start failing again. However, considering overexposed film is a borderline case, it is not worth breaking normal usa cases to fix it (I'll try to have both fixed without conflicts to each other, when time allows).
* Update 5th September 2026: ALT-Scann 1.20.12
  * Frame Centering Fix: Resolved AttributeError in is_frame_centered by forcing image inputs (PIL/NumPy) to NumPy arrays before processing.
  * HDR Dark Bracket Fix: Resolved periodic dark frame issues occurring every 8 frames in auto-bracket mode (PR https://github.com/jareff-g/ALT-Scann8/pull/277).
  * Frame VCenter Scaling & Offset Fix: Fixed hole offset sign and preview-to-capture coordinate scaling during vertical frame centering (PR https://github.com/jareff-g/ALT-Scann8/pull/280).
  * Focus View Crop Fix: Corrected unintended center cropping behavior on recent Linux kernel versions (PR https://github.com/jareff-g/ALT-Scann8/pull/275).
  * Resolution Parsing Fix: Resolved string parsing errors when applying resolution fine-tuning settings (PR https://github.com/jareff-g/ALT-Scann8/pull/282).
  * Note: Anyhow during the tests done for this release I have seen that the vertical centering is not working very well, I need to review it. For the moment it seems to work better with PT Level and Fine tune in manual.
* Update 14th November 2025: ALT-Scann 1.20.09
  * Arrange Bad frames counter to prevent Frame Align area width changes with each update.
* Update 31st October 2025: ALT-Scann 1.20.8 (in develop branch only)
  - Fix bug when handling I/O error: Command was resent imediatly when exception happened, whereas the retry is don eby reentering the captule_loop to capture again same frame
  - Fix inconsistencies in widget status in HWR capture (do not update HDR bracket widgets whe HDR disabled)
  - Fix inconsistencies in widget status in miscellaneous area (RW/FF speed not disabled while scanning)
* Update 25th October 2025: Merged all changes so far in develop branch to master branch
* Update 15th March 2025: ALT-Scann8 1.20. For the moment only in [develop branch](https://github.com/jareff-g/ALT-Scann8/tree/develop). Main changes:
  * Focus view now done on main window, no popup
  * Automatic Fine Tune: Adapts value dynamically so that frame is centered as much as possible. A [new page](https://github.com/jareff-g/ALT-Scann8/wiki/Frame-Align-%E2%80%90-How-does-it-work%3F) on the topic of frame detection in ALT-Scann8 has been added.
  * Result of scan session (frames scanned, number of errors) written to a file (ALT-Scann8.session.txt) in the captured frames folder (only when more than 1000 frames scanned in a row)
  * Splash screen and logo added
  * Added menus (for the moment only with links to help pages)
  * VisualDetect experimental feature implemented: Frames detected usign OpenCV instead of photo-transistor. Works very slowly, not more precise that standard detection method via photo-transistor.
  * Several bug fixes
* 17th February 2025 - ALT-Scann8 User Interface 1.11.25
  * Fix remaining bug in settings popup: Setting base folder should not affect target folder in use, only when selecting new one
  * Adjust font size of 'Frame Errors' label
  * Tune behavior of 'Existing' button on first start (start from base folder)
  * Fix widget status issue for all 5 widgets related to frame misalignment detection
  * Fixed regresion introduced by 1.11.20: ALT-Scann freezed upon first action (even clicking on 'exit') 
  * Move misaligned frame detection checkbox to main UI
  * Fix behavior of Base Folder/'Existing' button upon first run
  * Fix focus view issue (capture resolution changes after focus view enabled)
  * Integrate new version of rolling average 1.0.3
* 13th February 20205 - ALT-Scann8 User Interface 1.11.18 
  * Fix freeze when capturing to JPG with frame misalignment detection enabled 
  * Add exception hook to capture unexpected exceptions to log file
  * Fix bug in settings popup: Some settings (file type, frame alignment check) were not properly handled 
* 12th February 2025 - Add DNG frame align checker
  * ALT-Scann8 User Interface 1.11.17 
    * Allow frame alignment check while capturing to DNG files
      * This feature requires using the rawpy library, for which and I have not found a (simple) way to install it at system level in the Raspberry Pi, so needs to be installed using a python virtual environment. Here are the steps to do so:
        * python -m venv --system-site-packages altscann8 # Creates a virtual environment named 'altscann8'. 'system-site-packages' is to allow the venv to access packages installed at system level
        * source altscann8/bin/activate # Activates the virtual environment just created
        * pip install rawpy # Install the rawpy library, required to handle DNG files in python 
        * pip install numpy==1.26.4 # Required as when installing rawpy, pip will install a newer version of numpy that is not compatible with PiCamera2. Maybe just uninstalling the newer version on Numpy in the venv will also work, but I have not tested it
        * python /home/juan/ALT-Scann8/ALT-Scann8-UserInterface.py # At this point ALT-Scann8 can be run, and it should be able to detect misalignments in DNG files
        * deactivate # Exits the python virtual environment, returning to the standard command prompt
        * To run ALT-Scann8 later on, remember you'll need always to activate the venv before, otherwise frame alignment detection will not be available for DNG files
  * FrameAlignmentChecker 1.0.6
    * Add support for frame alignment check of DNG files - Needs rawpy library
    * Make zoom level persistent when opening new images 
    * Image viewer: Replace opencv imshow with a tkinter popup window: Allow to display several windows at once and does not interfere with python mainloop
* 11th February 2025 - FrameAlignmentChecker 1.0.4
  * Persist generated info in log file (dedicated directory)
  * Deal with borderline cases when detecting frame
  * Allow clicking on text box to display reported image
  * Clean program termination (no errors)
  * Cleaner program structure (using main function)
  * Handle case when letters are printed on the film, overlapping the hole (enforce hole minimum size)
  * Set hourglass cursor while processing
  * Display different counters for misaligned frames, and possibly empty frames
  * Display binary B/W image if clicking with the right mouse button
  * Write image path to command line if clicking with the middle mouse button
  * Allow resizing the image with '+'/'-'
* 11th February 2025 - ALT-Scann8 User Interface 1.11.16
  * Integrate latest version of is_frame_centered function, same as in FrameAlignmentCheck
* 10th February 2025 - New utility: Frame Alignment Checker 1.0.1
  * This utility can be used to perform an alignment check on existing captures. The code using to perform this check is the same as has been  recently introduced in ALT-Scann8 to perform the sam echeck while scanning is being performed
* 10th February 2025 - ALT-Scann8 User Interface 1.11.14
  * Move 'scan errors' counter to Frame align section, also rename to 'frame errors'
  * Change width taken by some widgets to prevent lower control area to be wider than upper
  * For existing config files, transform legacy name CentreWeighted to CentreWgt
  * Remove test data from UI after latest changes
  * Check frame misalignment also in DNG files (**Untested**)
    * This feature requires a couple of libraries (rawpy, imageio) which have to be installed via pip, which I prefer not to do in my system. If you give it a try and it works, let me know and I'll remove the warning.   
  * Fix bug when initializing widget when HDR Auto bracket enabled
  * More accurate detection of misaligned frames by using a new method. It handles both S8/R8, and the tolerance can be adjusted
* 8th February 2025 - ALT-Scann8 User Interface 1.11.8, Controller 1.1.5
  * Add misaligned frame error detection using OpenCV (enabled by default, can be disabled)
    * Tested only on Super-8, needs to be tested on regular 8 as it might not work
    * Also, it might not work when capturing to DNG files, since OpenCV does not support DNG directly (there is code to support DNG already implemented, however not tested as it required imageio and rawpy libraries which i prefer not to install on my system).
  * Keep fixed scale in plotter window (to better track evolution)
  * Controller to report PT level upon detect frame message (debug purpose)
  * Disable 'extra steps' checkbox when steps/frame set to manual
* 7th February 2025 - ALT-Scann8 User interface 1.11.6
  * Replace scan errors entry by label, as no user input is required. Also add % of errors
* 5th February 2025 - ALT-Scann8 user interface 1.11.5, ALT-Scann8 controller 1.1.3
  * Move log files to dedicated subfolder ('Logs')
  * Add scan error counter in UI (number of steps required to detect frame differ more than 20% from calculated number based on capstan diameter). Usually these error happen if you are not using a [pinch-roller](https://www.thingiverse.com/thing:5583753), or if the capstan/pinch-roller are [not clean](https://github.com/jareff-g/ALT-Scann8/wiki/Frequently-Asked-Questions#question-9)
  * Add separate log file for scan errors (''ScanErrors.YYYYMMDD.log) containing frames that failed the previous check, along with the number of steps that was required to detect them
* 1st February 2025 - ALT-Scann8 User Interface 1.11.4
  * Display text box to replace QR code if QR library not loaded
  * Display controller version in main window title
  * Add debug info in QR code to log file
* 1st February 2025 - ALT-Scann8 User interface 1.11.3, Controller 1.1.2
  * Change response to controller command CMD_VERSION_ID, previously returning only controller type (Nano or Pico), to return controller version as well.
* 29th January 2024 - ALT-Scann8 user interface v1.11.2, Controller v 1.1.1
  * Add vertical bar to signal progress of rolling plotter
  * When clicking on 'Stop Scan' button, terminate process properly (before Arduino was stopping in frame detection error)
* 28th January 2025 - ALT-Scann8 1.11.1
  * Fixed scan process slowdown issue. Root cause was the integrated plotter, that was refreshed inside the Arduino loop, and was too heavy for the available time slice. To avoid the issue, the integrated plotter is updated differently (rolling instead of scrolling display) so that it can be managed within the available tile slice. Also, by clicking on the integrated plotter window, the plotter can be disabled entirely, or even reverted back to the scrolling, heavy version if wished (but the slowdown problem will happen for sure).
* 28th January 2025 - ALT-Scann8 controller 1.1.0
  * Fix to improve synchronization of first frame after starting scan process. Before it could take up to 5 frames before gettign a full frame, now it will take one at most.
* 27th January 2025 - New version ALT-Scann8 1.11.0
  * All changes done in develop branch since 24th March 2024 have been merged into master branch. Details are listed below, plus the following changes done since last update of the wiki:
    * Bugfix: Upon first run, without config file, initialize resolution to 2048x1520
    * Bugfix: Handle capstan diameter properly (as float, also in spin-box)
    * Bugfix: Partial revert to original scan speed algorithm 
    * Bugfix: UV led brightness issue (when lower than 255)
    * Bugfix: Issue with settings when starting for the first time: Retrieve base folder differently (impact when started from Thonny)
    * Bugfix: Settings not properly saved when starting for the very first time
    * Bugfix: Problem with floating point spin-boxes after activating preview window. It seems that PiCamera2 QT preview window is changing the LC_NUMERIC locale to be the same as the LANG locale, which is causing the floating point problem when the LANG locale uses a comma for the decimal separator. Apparently by default in python the LC_NUMERIC locale is not set, which defaults to use always a dot for decimal separator in any language. So, to resolve this, the value of LC_LOCALE is saved at program startup, and restored each time the preview window in closed.
    * Enhancement: Removed redundant code, improve auto frame steps calculation
    * Enhancement: Keep current AE/AWB value when switching to manual
    * Bugfix: Fix Auto-Stop radio buttons UI, not disabled when checkbox disabled after changing selected radio button
    * Bugfix: Zoom view issues, view not fully restored after zoom disabled, and UI status (focus + zoom buttons) not properly restored if focus view closed using window close button ('X')
    * Bugfix: Remove wrong command assigned to font size and capstan diameter boxed in settings popup
    * Bugfix: Set auto exposure enabled when starting for the first time (no config file)
    * Bugfix: If Auto exposure not enabled in configuration file, start with manual exposure settings
    * Bugfix: When starting for the first time, auto-stop should be disabled, and options grayed out
    * Bugfix: Fix default value of frame fine tune at startup (set to 20, but saved as 50 if no other changes are done)
* 1st January 2025 - ALT-Scann 8 1.10.67 (delivered in develop branch only) + Controller 1.0.26
  * Fix error in log when selecting empty folder as target folder (no functional impact)
  * Change behavior when normalizing values): When value out of bounds, set to lower/higher instead of default.
  * Bug fixed: When setting UV led brightness to less than 255, led was powering off right after clicking on 'start scan' button (there was an initial power on at the start, but remained off thereafter). The problem was caused by a 'tone' statement happening also when starting scanning, since in Arduino Nano the tone library uses the same timer than the Pin 11 uses for PWM mode. Performing the tone at the start, and introducing a small delay after, appears to fix the issue.
  * Fix issue when opening popups (for 'target folder not available') before main window is created: Blank window was displayed in the background.
* 14th December 2024 - ALT-Scann8 1.10.64 (delivered in develop branch only) + Controller 1.0.24
  * Change algorithm to control scan speed in controller 
  * Fix bug in UI: Match margin spin-box disabled on startup when checkbox enabled
* 25th November 2024 - ALT-Scann8 1.10.63 (delivered in develop branch only)
  * Feature: Rearrange frames to make QR code bigger
  * Bugfix: Fix issue while switching from automatic exposure to manual
  * Bugfix: Fix issue when disabling debug mode in simplified UI
  * Feature: Give user the possibility to abort if base folder or target folder are not accessible
  * Feature: Add new control to allow setting UV led brightness
  * Feature: Add new button to allow manual activation of plotter (to allow PT/UV led adjustment)
  * Bugfix: Auto stop by number of frames only if selected (before it was happening unconditionally, when counter reached zero)
  * Bugfix: Set proper resolution on startup, when previous session info is not restored
  * Bugfix: Correct typo in set_base_folder, when calling AskDirectory (parent instead of parent)
  * Bugfix: Fix preview module display: Not having any effect (all frames displayed independently of value)
  * Bugfix: 'Damaged film' frame was not fitting within the main window
  * Bugfix: Collect film faster when doing film slow forward
* 24th March 2024 - ALT-Scann8 1.10.53
  * Bugfix: Set manual exposure at camera when disabling automatic
  * Bugfix: Do not allow to set a non-existing folder as base folder
  * Bugfix: Resolution was not saved
  * Set 'Settings' button at the bottom of the top left area of main window
  * Make S8/R8 buttons fill the frame they are in
  * Add 'ms' label after exposure spin-box
  * Separate configuration data from session info. Configuration always loaded, session info optional. Session data includes:
    * Negative image
    * Film Type
    * Scanned frames
    * Pending frames
    * File type
    * Target directory
    * Capture resolution
    * HDR Active
    * HDR settings
  * Added QR code in debug mode with debug info
    * Requires qrcode library to be installed: _sudo apt install python3-qrcode_
  * Add library versions to QR code
  * Display popup with QR info when clicking on QR code
* 21st March 2024 - ALTScann8 1.10.46
  * Minimize settings popup window when selecting home folder, to prevent it hides folder selection dialog
  * Replace expert/experimental/plotter modes by simplified UI mode
  * When simplified UI is enabled, arrange settings as follows:
    * Exposure = Automatic
    * WB = Automatic
    * Steps per frame = Automatic
    * PT level = Automatic
    * Frame fine tune = 20%
    * Scan speed = 5
  * Add 'Capstan diameter' to settings popup so that default number of steps per frame is calculated based on it
  * Rearrange/rename 'Scanned Frames' and 'Frames to go' boxes (same values organized differently)
  * Display base folder in relevant button in settings popup window
  * Bugfix: Enable/disable plotter mode in Arduino when switching UI simplified mode
  * Persist log level in configuration file
  * Arduino 1.0.21:
    * Make auto PT level range wider (10-90% instead of 20-80%)
    * Increase speed of film forward function (film backward left as is since it requires manual intervention)
    * Reduce frequency of take-up reel when performing film forward function
* 19th March 2024 - ALT-Scann8 1.10.45 - Main changes commits 8-19 March (ALT-Scann 1.10.18-44)
  * Create button 'Settings' to display settings popup 
  * Add new option to settings: 'Color coded buttons' to highlight buttons with specific colors when active
  * Move Fahrenheit checkbox to settings menu
  * Move log level drop-down to settings menu
  * Move resolution / file type drop-downs to 'settings' dialog
  * Set 2028x1520 as default resolution
  * Set S8 by default
  * In miscellaneous area, add emergency exit button (exit without saving configuration)
  * Refactor code to handle status of widgets depending on other widgets
  * Adjust some font sizes to make them more readable (scanned frames, frames to go, target folder)
  * Add dedicated persisted option for automatic exposure (vs exposure=0 before)
  * When scanning, display FPS instead of FPM
  * Merge exposure/WB 'match wait' check-boxes in a single one
  * Only manual Exp/WB values are persisted in session data, not automatic ones
  * Arduino 1.0.20: Rwnd/FF with film in film gate, fixed Film-in-film-gate protection, broken due to another change 
  * **If you have problems when starting this version, please try deleting the ALT-Scann8.json file**
* 7th Mar 2024 - ALT-Scann8 1.10.17
  * Autosize: On startup UI resizes itself to match screen size. **It might result in font being too small**, if screen resolution is too low. In such cases you can us command line parameters '-f <font size>' (to set a bigger font) and -b (to add scrollbars to UI to make all elements accesible)
  * Store manual WB values separated from AWB calculated ones
  * Control widgets enabled while scanning by default. If you prefer to have then disabled use '-w' command line parameter
  * Refresh AE/AWB values as per 'preview module' value (can be used to speed up scanning, at the cost of fewer updates in UI)
* 2nd Mar 2024 - ALT-Scann8 1.10.14
  * Command line option (-b) to force scrollable main window (in case UI does not fit in smaller screens)
  * New command line parameter (-f) to define UI font size (default 11). Alternative option when UI does not fit on screen
    * Adjust UI widgets (preview canvas, plot window, hole markers) according to  font size 
  * Make 'Enter last captured frame' popup modal, and displayed always on top (cannot be hidden by main window). Also:
    * Default to the highest frame number in selected folder
    * Display error message if existing frames would be overwritten
  * Convert steps/frame and PT Level auto buttons to buttons, instead of checkboxes
  * Adjust sprocket hole markers for better match
  * Convert AE+AWB back to buttons (from checkboxes)
  * Disable all functional widgets while scanning
    * Control widgets can be left enabled as before if command line parameter -w is used
* 24th Feb 2024 - ALT-Scann8 1.10.0
  * Merged in Master all the changes from Develop 1.9.37 (listed below) plus a couple additional changes:
    * Undo two recent changes, done with the idea of optimizing captures, but that finally had the opposite effect:
      * Except for DNG and PNG captures, which require (DNG) or benefit from (PNG) capturing using a request, capture the image from PiCamera2 and save it using PIL library
      * Use the preview display thread to display preview images instead of displaying them in the capture loop, as it is more efficient
* 22nd Feb 2024 - ALT-Scann8 1.9.37 (in develop branch only)
  * New version committed to develop branch, in anyone can test it before I merge with Master. Main changes:
    * Mapped 9 new camera controls from LibCamera
    * AeConstraintMode: Sets the constraint mode of the AEC/AGC algorithm
      * Normal - normal metering
      * Highlight - meter for highlights
      * Shadows - meter for shadows
    * AeMeteringMode: Sets the metering mode of the AEC/AGC algorithm
      * CentreWeighted - centre weighted metering
      * Spot - spot metering
      * Matrix - matrix metering
    * AeExposureMode: Sets the exposure mode of the AEC/AGC algorithm
      * Normal - normal exposures
      * Short - use shorter exposures
      * Long - use longer exposures
    * Brightness: Adjusts the image brightness where -1.0 is very dark, 1.0 is very bright, and 0.0 is the default "normal" brightness. 
    * Contrast: Sets the contrast of the image, where zero means "no contrast", 1.0 is the default "normal" contrast, and larger values increase the contrast proportionately.
    * Saturation: Amount of colour saturation, where zero produces greyscale images, 1.0 represents default "normal" saturation, and higher values produce more saturated colours. 
    * AnalogueGain: Analogue gain applied by the sensor.
    * ExposureValue: Exposure compensation value in "stops", which adjusts the target of the AEC/AGC algorithm. Positive values increase the target brightness, and negative values decrease it. Zero represents the base or "normal" exposure level.
    * AwbMode: Sets the mode of the AWB algorithm
      * Auto - any illumant
      * Tungsten - tungsten lighting
      * Fluorescent - fluorescent lighting
      * Indoor - indoor illumination
      * Daylight - daylight illumination
      * Cloudy - cloudy illumination
  * Fix errors when exiting  application
  * Capture resolutions taken from camera (those flagged with * are cropped, require adjusting lens)
    * Two non-native resolutions (1024x769, 640x480) added for convenience (smaller file size) - Use cropped resolution, require lens adjustment
  * Some code converted to classes in external files. **It is important to copy all python files together with ALT-Scann8.py**
  * Exposure range limited from 0 to 1 second
  * Persist main window position
  * Correct auto exposure/WB update in UI
  * Adapt ranges accepted by camera-related widgets to values accepted by PiCamera2 
  * Added frame with average times used by differetn scannign tasks (preview, save, exp/wb adaptation)
  * Cleanup of UI and several bugfixes a bit everywhere
* 15th Feb 2024 - ALT-Scann8 1.9.23
  * Fix problem and inconsistencies in folder creation/selection buttons.
  * Prevent spinboxes from being modified with arrow keys when they are in automatic mode (can still be modified using widget controls)
  * Frames to go: Add a 5 sec delay before count down starts (allow user time to type in the number)
  * Replace toggle buttons for spinboxes with automatic mode by real checkboxes.
  * Unique auto checkboxes for both white balance channels
  * Background color of spinboxes set to 'pale green' when in automatic mode
  * Align labels of spinboxes 
* 14th Feb 2024 - ALT-Scann8 1.9.22
  * Added support to capture raw images to DNG files
    * Note: DNG files are not supported by AfterScan (and probably will never be). This is provided for people doing post-processing elsewhere
  * Fixed bug in Arduino resulting in broken automatic steps/frame
* 13th Feb 2024 - ALT-Scann8 1.9.21
  * As already anticipated, there was a bug in 1.9.20 (maybe more?). When scanner started, everything freezed. This version corrects the issue.
* 13th Feb 2024 - ALT-Scann8 1.9.20. **Warning**: This version has quite a lot of changes (not only in the affected areas), so bugs are expected. It you want to stay safe, I have created a [stable branch](https://github.com/jareff-g/ALT-Scann8/tree/stable) (1.9.12 for now) that you can use. That branch will be updated less frequently.
  * Improved field validation. Now values entered via keyboard are validated, and highlighted in red if not inside the correct range. they will become back once the value is correct. When scanning is active, value input via keyboard is disabled, to avoid disrupting the scan process (but some values can still be modified using arrow keys as before).
  * Bugfixes
    * Sharpness value was handled by the UI but never set at camera level, except at init time (so always 1)
    * Set exposure at camera after configuration read
* 12th Feb 2024: ALT-Scann 1..12
  * UI harmonization (spinbox handling, buttons appearance, value validation) 
  * Display exposure in ms instead of arbitrary conversion
  * Add button to toggle UI between full and minimal modes
  * Allow preview window to be manually closed without application crashing
  * Expert mode, experimental mode and plotter are enabled by default now
  * Several bugfixes (details in commits)
* 10th Feb 2023: ALTScann8 1.9.5 - Changes since last update
  * Improved frame detection for cases where film is clear or even transparent around sprocket holes
  * Display minimum value in integrated plotter
  * Auto PT level mode: Calculate threshold only when minimum steps per frame are reached (cleaner plotter graph)
  * Prevent unrecognized Arduino command 86 when not using expert mode
  * Rename 'Focus control' frame to 'Zoom control'
  * Convert S8/R8 buttons to Radio Buttons
  * Scanner Auto-stop
    * Disabled by default: Added checkbox to enable/disable it
    * Two auto-stop trigger modes (film detection, frames-to-go counter reaches zero)
    * New algorithm for film detection. Should work better now
  * Display warning popup if files might be overwritten in target folder
  * Few bug fixes in Arduino code to prevent potential issues (parameter validation for 3 commands lacking it)
  * Regression fixed: ALT-Scann8 was crashing when 'Negative'Film' button was selected 
  * Few UI bug fixes
  * Logs added to try to identify origin of random bug (plotter stops plotting data) 
* 5th Feb 2024: ALT-Scann8 1.9.0
  * Replace 'HQ' button with drop down with different resolutions (although minimum captor in HQ camera is always "2028x1520" at the minimum, so no speed gain
  * Replace file type (jpg/png) radio buttons with drop down
  * Add line with threshold level to integrated plotter
  * Extra steps can now be set to negative values (-30 to +30). When negative, they are subtracted from the minimum number of steps where Arduino will start considering the photo-transistor, if positive is still the same, unconditional number os steps are done after frame is detected, before snapshot is taken. Normally, if extra steps needs to be used, it means there is something wrong elsewhere.
  * Display popup warning when running out of disk space
  * Move Multi-exposure frame to experimental area (as final results are not as good as expected, mainly due to lack ho homogenity in the brightness of the video (lot of flickering)
  * Include raw mode 1332x990 (120.05 fps) in experimental mode (-x) only. This allows faster scanning (350FPM with no stabilization delay), but requires to physically open the zoom in the lens since HQ camera appears to use only the center of the sensor. Not very useful, just 'experimental'
  * Fixed bug where scan process would become progressively slower
* 28th Jan 2023: ALT-Scann8 1.8.40 - Merge in place (working)
  * Mertens merge done while scanning, by the Raspberry Pi, is working now but, as anticipated, it comes at a cost: 12 frames per minute vs 35 FPM with the 'standard' HDR capture (3 frames to be merged at post-production by AfteScan).
* 27th Jan 2024: ALT-Scann8 1.8.35 - Merge in place
  * Committed by mistake, untested
  * Attempt at performing the Mertens merge at the Raspberry Pi, right after capture, ir order to make better use of the delays while the HQ camera adapts the exposure for the different captures. The two theoretical advantages are that the merge time os overlapped with the capture (so that it does not need to be done at post-processing) and that only one file per frame is saved (less disk space required). However, still to be seen if this is operational with the RPi4 (even the RPi5), since Mertens merge is heavy.
* 26th Jan 2024: ALT-Scann8 1.8.33 - This version bring a couple of important fixes on Arduino side that should allow the scanner to operate at higher speeds without stability problems
  * Add 'video time' in current frame box
  * Prevent drawing in the top 15 pixels of plotter area
  * Better adjust of R8 hole markers
  * Bugfix: Scan process terminated when delay due to skipped Arduino command was too long
  * in Arduino (1.0.2)
    * Auto-stop at end of reel when doing film forward (not yet working)
    * Bugfix: While scanning, sometimes an extra snapshot was taken while the film was moving. This is now corrected
    * Bugfix: Enforce a minimum margin when detection PT level
* 23rd Jan 2023: ALT-Scann 1.8.31
  * 'HQ On' Button: Activate capture in full-res (4056, 3040) when selecting this one
  * Remove (hide) 'Turbo On' button as it doesn't seem to have any effect on the capture speed
  * Better tooltip positioning to minimize conflicts with mouse cursor
  * Make sure tooltips are not off-screen (when window is on the extreme right of the screen)
* 20th Jan 2024: ALT-Scann8 1.8.30: Added tooltips
* 20th Jan 2023: ALT-Scann8 1.8.25: Implemented small-screen mode
  - Added 'small window' mode to allow usage with lower resolutions (use -1 command line parameter)
  - Also rearranged widgets to make them better fit in a smaller space
  - Blocked update of some widgets when not in expert mode: Default (simple UI) mode works again, expert mode is no longer the default (use 
-e command line parameter to enable it)
  - Allow HDR bracket up to 400ms (vs 200 before)
* 13th Jan 2024: ALT-Scann8 1.8.21
  - Increased top limit of HDR bracket from 200 to 400 ms
  - Again, take-up algorithm reviewed to make it work as intended. This time a major flaw has been identified that was causing take-up reel to act erratically, especially when changing scan speed. Now it should be more consistent, making the take-up action independent is scan process. Still, tension is kept to a minimum intentionally, so pinch roller is still strongly recommended (i.e. mandatory) with ALT-Scann8
* 5th Jan 2024: Fixed bug (caused by recent UI rearrangement) preventing scan process to start
* 3rd Jan 2024: Added a link to the [ALT-Scann8 Discord server](https://discord.gg/gJmNvHcQ) in the project Readme
* 3rd Jan 2024: Added a [FAQ page](https://github.com/jareff-g/ALT-Scann8/wiki/Frequently-Asked-Questions) in the Wiki
* 2nd Dec 2024: ALT-Scann8 1.8.16
  - Disk space is now monitored during scan. If less than 500MB remain, scan process stops, to allow doing some cleanup, and prevent app crashing, and losing progress. This brings an additional dependency ('psutil'), that needs to be installed in your PC
  - Couple of changes in Arduino
    - Reels are now unlocked by default, they are engage only when needed. 'Unlock reels' is retained for now, but the idea is to remove it since it should not be useful any more
    - New button to perform 'slow backward'. This is only available in experimental mode since it requires manual operation (reel A needs to be moved manually to collect outgoing film). Can be useful in some situations, as I found myself manually moving the capstan back to go back to a frame already passed by
* 2nd Dec 2024: ALT-Scann8 1.8.15
  - Removed code supporting PiCamera legacy
  - Real-Time display now shows the same image that the one being captured. Plus. When zooming in, the view can be moved right to the edges of the image
* 30th Dec 2023: ALT-Scann8 1.8.11. HDR exposure bracket reformulated so that the automatic exposure reported by the HD camera is always in the middle of the bracket (as long as possible, if AE reported is too low it might not be). Only tested with 3 exposures, if you use 5 and detect any problem, please open an [issue](https://github.com/jareff-g/ALT-Scann8/issues).
* 29th Dec 2023: **Please skip version 1.8.9, which is generating wrong filenames, use ALT-Scann8 1.8.10 instead**. In Multi-exposure mode, use 3 exposures instead of 4. Can be easily changed to 5 by modifying the variable hdr_num_steps. Current version of AfterScan (commit of today) should be able to handle anything between 2 and 5 exposures.
* 29th Dec 2023: New widget in UI to estimate remaining scanning time. You have to enter the remaining number of frames to be scanned (can be done at the start, or at any time during the scan) and the remaining time will be calculated according to the current scan speed. Below you have an average of the number of frames in a reel, depending on the reel diameter and film type:
  #### <a name="reel-frames"></a>
  | Reel diam. | #Frames 8mm | #Frames S8 |
  | -------- | -------- | -------- |
  | 7,6 cm | 4150 | 3500 |
  | 10,2 cm | 8300 | 7000 |
  | 13 cm | 16600 | 14000 |
  | 15 cm | 24900 | 21000 |
  | 18 cm | 33200 | 28000 |

* 9th Dec 2023: Added automatic multi-exposure bracket calculation. Every 8 frames the exposure bracket is recalculated based on the user defined bracket width,  and the automatic exposure reported by the camera. Also rearranged widgets for the new ones to fit, plus some other changes (more details in commit comment)
* 5th Dec 2023: Fixed bug causing error on startup
* 30th Nov 2023: Optimization of HDR capture + logging change (v1.8.2)
  * Changed the multi-exposure capture algorithm to avoid 25% of exposure catch-up dry run captures. This should speed up a bit multi-exposure captures (in my case, using a 60 ms exposure bracket, moved from 30 fpm to 35 fpm)
  * Most of logging.info statements should be logging debug. Changes them.
* 23rd Nov 2023: Added changes to the way multi-exposure scan is managed
  * Move focus control buttons to the right of 'Focus Zoom' button, to make space for new widgets
  * Redistribute elements in expert area to allow inclusion of new widgets
  * Added dynamic maximum photo-transistor value to integrated plotter
  * Create new area with widgets to adjust multi-exposure parameters. All these parameters can be changed at any time during the scan (except the 'Activate' checkbox)
    * Active: Enables multi-exposure capture (replaces the 'HDR On' button)
    * View x 4: Display preview with all 4 exposures (to facilitate adjustment of exposure bracket with the controls below), instead of second frame of each set as it does by default when working in this mode
    * Min exp: Lower exposure in the bracket
    * Man exp: Higher exposure in the bracket
    * Adjust bracket: Arrange exposure range relative to camera detected auto-exposure
  * Below there is are two snapshots showing how the new controls allow for better exposure adjustment in multi-exposure capture mode (default multi-exposure bracket on the left, adjusted on the right):

    <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/b1fd9e13-f6b2-4d6b-956c-929fa83cd425" width="400" height=auto align="center">
    <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/d8c7877e-9a04-4c64-8ba7-f156a7775457" width="400" height=auto align="center">

* 20th Nov 2023: Some minor (but relevant) updates to yesterday's changes
  * Uploaded video with a side by side comparison of a normal capture against a multi-exposure one. You can find it [here](https://youtu.be/9IuzHxam-iU).
  * Change frame bracket from 10-150 ms to 0.9-56 ms (resulting merged image looks better)
  * Change number of dry run shots from 9 to 4 (same results, tried with 3 but did not work). Not ALT-Scann8 can do 30 frames per minute in pseudo-HDR mode, instead of 10 with previous version.
  * Added 'win.update()' calls to have more reactivity in the UI while processing HDR
* 19th Nov 2023:
  * Completed the 'HDR' (not really HDR) implementation started one year ago. 
  * When enabling HDR (via 'HDR On' button) ALT-Scann8 will capture 4 snapshots for each frame, with different exposures, that can later be merged (using the bash script I just commited) in a more detailed image. A sample of the resulting video, compared to a standard scan, is copied below.
![Captura desde 2023-11-19 20-00-42](https://github.com/jareff-g/ALT-Scann8/assets/98735354/89bc70dc-f2aa-4fba-9e92-b98eca6936f9)
  The problem with this new capture type is that it is terribly slow, increasing by a factor of 20 the standard scan time of ALT-Scann8, so for the moment I'll not integrate any dedicated processing in AfterScan. If you decide to use it, you can merge the frames using the 'MergeImage' bash script (windows conversion welcome) and then process the resulting frames with AfterScan as usual.

    So, for the moment, this capture mode will not evolve much (maybe will try to optimize the exposures a bit), but I might give it a second look when I'll get my hands in a Raspberry Pi 5: In the presentation video from the RPi foundation they mentioned there could be a way to handle HDR with the RPi HD camera; If it does (nothing concrete yet), this could be a more reasonable alternative for this kind of capture.
* 16th Nov 2023:
  * Auto-stop at the end of the reel. When there is no more film passing through the film gate, the scan process automatically stops.
  * Would like to do the same for Rewind/FF, but without additional hardware seems not feasible.
* 15th Nov 2023:
  * Yet another take-up algorithm. This time it is simpler and like I have said before, should work properly in all conditions (small/big reels, scan at any speed, advance film forward). I'm not using the latest traction switch from Torulf, but I think it should work fine also, otherwise let me know.
* 14th Nov 2023:
  * Added widget with integrated plotter displaying the level reported by photo-transistor. It can help to make a quick adjustment of the height of the photo-transistor without the need to fire up Arduino IDE. It is enabled with the -p command line switch. Due to the extra I2C traffic it generates, I recommend to use it only when required, as it slows down the whole processing.

    <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/ba32406e-bcba-47da-80f4-5a52ea988eb3" width="400" height=auto align="center">

    <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/7c261b10-85bc-4224-843f-a48792f0f1ce" align="center">

* 10th Nov 2023:
  * Split 'Fine tune' into two new values:
    * 'Fine Tune': Set automatic PT Threshold to a value between 5% to 95% of the difference between the minimum and maximum Phototransistor reported values
    * 'Extra steps': Perform between 0 and 20 additional steps after frame has been detected
  * Remove 'Boosted threshold' in experimental area (same can be achieved by setting 'Auto PT Threshold' to 90%)
* 6th Nov 2023:
  * Reintroduced the progressive speed slowdown when frame is about to be detected. It was removed a few weeks back, due to concerns about its effectiveness, however after additional tests I can confirm it helps to have a better frame positioning. To give users  choice, it is linked to the 'Scan speed' parameter, so that at the highest speed there will be no slowdown at all (so, less position accuracy). As the scan speed is reduced, the slowdown  will increase, providing more accuracy in the frame position, at the cost of a (slightly) lower speed.
* 4th Nov 2023:
  * Changes 'Manual scan' to 'Damaged film'
    * Added one more button for 'Manual scan' feature, to allow advancing frame by 5 or 20 steps 
    * Added 'Boosted threshold' checkbox to allow 'degraded mode' auto scan of films with damaged holes; Frames alignment will not be perfect (too high) but can be masked to a certain extent using the 'fake fill' feature of AfterScan. Below you can see how th e'boosted threshold can help to handle damaged films (line in red is the PT Threshold, line in blue the actual PT level):

Normal film: <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/218a20d5-2194-4959-945b-12d2ed82d5bf" width="400" height="300" align="center"> 

Damaged film: <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/27bf4a5d-f8aa-443c-be53-724ce649260d" width="400" height="300" align="center"> 

* 2nd Nov 2023:
  * Added 'manual scan' feature in experimental area. Can be useful as last resort in case you have a film fragment with damaged sprocket holes, as shown in the image below. Only for short fragments, as this is a heavy manual operation. The two buttons provided are:
    * Advance: Makes the capstan move forward by 5 steps (to allow visual frame align)
    * Snap: Takes a snapshot of the current image and moves to the next frame (more precisely, advances the capstan by the number of steps in the 'Steps/frame' value).

      <img src="https://github.com/jareff-g/ALT-Scann8/assets/98735354/9d0b9ab7-8fce-43b7-98d5-9ecb7220fb9b" width="200" height="150" align="center"> 

* 26th Oct 2023:
  * Rearranged code in Arduino and RPi Pico controllers to make them closer and facilitate future changes. __Not tested yet!__
* 17th Oct 2023: 
  * UI Homogenisation. Changed widgets used in earlier versions (inspired by T-Scann 8) to spinboxes, as it is more in line with newer widgets that have to be modified in the same way.
* 14th Oct 2023:
  * Started one thread in '[Discussions](https://github.com/jareff-g/ALT-Scann8/discussions)' to see if there's anyone out there using this software
  * Delivered a few bug fixes for the 'Scan speed' feature
  * Changed the frame detection algorithm to be less strict; unexpectedly, seems to work better like this, captured frames are now more stable.
    * As part of this change, the default number of steps required to advance one frame (overridden by the automatic calculation, but still required)  is not hardcoded anymore, instead it is calculated from the capstan diameter (hardcoded for mine, at 14.3 mm, but soon to be customizable from the UI). This is important as it is used to correct the runtime value in case the automatic calculation goes wrong.
* 12th Oct 2023:
  * In the same lines as the automatic PT level control, I have added automatic calculation of steps per frame. Calculation is based on the average number of steps per frame for the last 32 frames (less than 2 sec). For the moment is seems to work fine, but still under observation, as physical factor (dust in capstan and pinch roller) might cause high variations in the number of steps required to advance one frame.
  * Also added control of the speed of the scanning process, via a spinbox in the UI (Scan Speed) that can be adjusted from 1 (slowest) to 10 (fastest). This was the user has more control on the process, being able to select a slower speed to have a better precision in frame positioning.
* 8th Oct 2023:
  * New field 'Fine tune' added to the 'Frame align' section. It allows so slightly adjust up or down the position of the captured frame. To move it up, set a positive integer (1 to 20) in this field, and that number of extra steps will be performed after frame detection. To move it down, set it to a negative number (-1 to -20), and the photo-transistor threshold level used to decide a frame has been detected will be lowered accordingly. The 'move up' option has been well tested, the 'move down'  alternative still has to undergo additional tests (feedback is welcome).
  * After a few days test, it seems automatic PT level algorithm is quite trustable: I can leave the scanner unattended for the full session, and have no surprises later. However, please take care that the 'Steps/Frame' value is well adjusted (10-20 steps below the real number of steps required to advance a frame) otherwise it wont work.
* 2dn Oct 2023: 
  * Made automatic PT level optional: Can be enabled/disabled by double-clicking in the 'PT Level' spinbox
  * Some improvement done in the PT Level auto calculation in order to have a quicker reaction when changes in the film condition arrive
* 1st Oct 2023: Automatic PT Level: This feature allows the scanner to handle different types of films (commercial with transparent edge, overexposed film...) automatically. Arduino code is keeping track of recent min/max values of detected photo-transistor signal level, and sets the threshold to 70% of the difference. In the coming days I'll see if keeping the option of enforcing a manual level is worth it, for the moment the automatic mode seems to work fine (let me know otherwise).
