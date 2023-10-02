* 2dn Oct 2023: 
  * Made automatic PT level optional: Can be enabled/disabled by double-clicking in the 'PT Level' spinbox
  * Some improvement done in the PT Level auto calculation in order to have a quicker reaction when changes in the film condition arrive
* 1st Oct 2023: Automatic PT Level: This feature allows the scanner to handle different types of films (commercial with transparent edge, overexposed film...) automatically. Arduino code is keeping track of recent min/max values of detected photo-transistor signal level, and sets the threshold to 70% of the difference. In the coming days I'll see if keeping the option of enforcing a manual level is worth it, for the moment the automatic mode seems to work fine (let me know otherwise).
