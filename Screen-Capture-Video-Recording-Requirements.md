**FloWave.US** analyzes digital video recordings of duplex or brightness mode (B-Mode) ultrasound screen captures. 

For the best results, the screen capture should meet the following requirements:  
* **High Definition Acquisiton**: video recordings of the ultrasound screen should be acquired at a mininmum sampling rates of 30 frames per second.  
* **View of On-Screen Scales**: screen captures must include the manufacturer's calibration scales (e.g. velocity, distance, time) to convert pixels into the units of interest. 
* **Complete View of Ultrasound Screen**: screen captures must include the complete B-mode or duplex image and not be cropped. 
* **MATLAB Compatible Video File**: digital video files must be saved/converted to an AVI or MOV format.  
  * Windows 7 or later: AVI or MOV  
  * Macintosh: MOV only  
* **Removal of On-Screen Calculations/Markings**: on-screen calculations (e.g. cardiac cycle gates) should be turned off during the video recording to avoid obstructing the view of the B-Mode or duplex image. 

## Screen Capture Video Recording Equipment
Video recording equipment can typically be connected to the ultrasound scanner's video output or composite output port. 

Screen captures acquired with the following equipment have been used successfully with FloWave.US: 
* [Sony DVD Recorder (VRD-MC6)] (https://esupport.sony.com/US/p/model-home.pl?mdl=VRDMC6 "Sony DVD Recorder")  
* [Startech Video Capture Device (USB3HDCAP)](https://www.startech.com/AV/Converters/Video/usb-3-0-video-capture-device-hdmi-dvi-vga~USB3HDCAP "Startech USB")  

_Please submit a [comment](https://github.com/ccoolbaugh/FloWave.US/issues/11) if you find success using a different type of recording equipment so we can keep the above list up to date._ 

## Video Converter / Editing Software
We use the [WinX HD Converter Deluxe software](https://www.winxdvd.com/hd-video-converter-deluxe/) to convert our DVD video recording files to a video type compatible with MATLAB. 

Other software can be used; however, the final video type (i.e. video codec) must be [supported by your computer's version of MATLAB](https://www.mathworks.com/help/matlab/import_export/supported-video-file-formats.html). 

Please visit the DVD Video Conversion guide for more information about formatting DVD screen capture recordings to digital videos for MATLAB. 