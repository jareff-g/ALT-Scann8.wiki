### Description of UI elements in ALT-Scann 8
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/208230952-d42f3e6d-1757-4104-8cae-d96873e6c9a9.png" width="800" />
</p>

* **START Scan**: Initiates the film scanning process
* **Target Folder**: Defines the folder where scanned frames will be stored
  * **New**: Creates a new folder in user's home folder
  * **Existing**: Selects an existing folder
* **Scanned frames**: Displays the sequential number of the frame being scanned. It also displayed the number of frames scanned per minute, calculation based in the last 60 seconds
* **Film type**: Selects the type of film being scanned. R8 has bigger holes and smaller frames than S8 (details can be found in [Wikipedia](https://en.wikipedia.org/wiki/Super_8_film)
* **RPi Temp.**: Raspberry Pi's temperature
* **Exit**: Terminates application (current settings are saved on exit, so that they can be -optionally- reloaded upon next start, to allow continuing at the same point in case of problems 
* **Movie Forward**: Advances the film, without scanning, while the film is routed via the film gate. Slightly faster than scanning in case some scene needs to be skipped
* **Single step**: Advances one frame
* **Snapshot**: Takes a snapshot of the current frame, using a different file name pattern to avoid interfering with the scanned frame sequence
* **'<<'** (Rewind): Rewinds the film, with the film routed via the upper path of T-Scann 8. ALT-Scann 8 will try to detect if film is still routed via the film gate, and block the operation in case it does. However, the detection mechanism is based in parameters that might vary for each scanner, so be ready to power down your scanner the first time you try this in case it doesn't work.
* **'>>'** (Fast Forward): Same as previous point, but advancing the film. Same warning.
* **Unlock reels**: Sometimes you will need to manually move the reels and/or capstan. This button will set the stepper motors in neutral so that you can do it.
* **Negative image**: Inverts the color of the captured image to allow handling negative film (untested with actual negative film, not sure resulting images will look fine).
* **Real time display ON**: Activates PiCamera2 preview window. As stated in the readme of this project, preview mode of PiCamera 2 is not really usable for scanning, however it is still a must to allow focusing the camera. Therefore it is only activated on demand via this button
* **Focus zoom**: Zooms the image in order to make the film grain more visible, to facilitate the focusing process. 

**Note**: Current version of the code displays three additional buttons for functionalities (HDR, HQ, Turbo) that have not been completed, and probably never will. Please ignore them.