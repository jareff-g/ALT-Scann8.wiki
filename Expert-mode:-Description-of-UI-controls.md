### Expert mode
Expert mode can be enabled with command line parameter'-e'

![image](https://github.com/jareff-g/ALT-Scann8/assets/98735354/c1adba00-003e-4d5a-946e-4daa3da4f1ad)

* **Auto Exposure / White balance area**
  * **Exposure**: Double clicking on this widget disables or enables automatic exposure. When disabled, manual adjustment of exposure value of the camera is allowed.
  * **AWB Red/Blue**: Same as for the exposure, double clicking on this widget allows to enable/disable automatic white balance. When disabled, values for the red and blue gains of the camera can be manually set. 
  * **Match margin**: This one affects both automatic exposure and automatic white balance. When set at 0%, no margin will be allowed, the process will wait until the camera has determined the correct value for AE or AWB. 100% will allow some margin (8000 um for exposure, 1 for WB) so that the scanning process will continue as soon as the camera exposure ow white balance value is within that margin. Intermediate values allow to balance the scanning speed vs AE/AWB accuracy.
  * **Catch-up delay**: Can be selected when the corresponding value is in automatic mode (gray background). When selected, the scanning process will wait until the camera sets the automatic exposure or white balance value (wihtin the tolerance specified by 'Match margin field).

* **Focus control**: Allow to select a specific area of the image when performing focus. Also zoom in and out of the image.
* **Frame align area**: These parameters are critical in achieving frames to be correctly positioned before the snapshot is taken. Since October 2023, both can be automatically calculated by ALT-Scann8, so no need to adjust them manually in most cases. If you face a specific case where automatic settings do not work, manual mode can be toggled by double clicking on the text box for each value. Anyhow below you can find a brief description of each field.
  * **Steps/Frame**: Number of steps to be performed by the stepper motor to advance to next frame. This parameter depends on the total diameter of the capstan (3D printer piece + thickness of material recovering it). 
  * **Fine tune**: Allows minor adjustment of the frame up or down. If the deviation is big, it is better to adjust the filmgate, moving it to the left (moves the frame down) or to the right (moves it up).
  * **PT Level**: Since the previous parameter (steps/frame) may not not be enough to precisely position the frame, this second parameter is used to achieve a more precise position. After the stepper motor has unconditionally advanced the number of steps defined by the previous parameter, the scanner will perform additional steps, checking after each step if the photo-transistor has reached the level indicated here; If it does, it will stop and take the snapshot, otherwise it will perform another step and check again. This parameter depends on multiple factors, among them the IR led and photo-transistors used in each specific scanner build, but also the film might have an influence.
* **Speed / Quality**
  * **Scan speed**: This value allow adjusting the scan process speed. Can be set from 1 (slowest) to 10 (fastest).
  * **Stabilization delay (ms)**: When using faster scan speeds, captured image can be blurry. This parameter pauses the process for the number of milliseconds stated in order to allow the film to completely stop before the snapshot is taken.
