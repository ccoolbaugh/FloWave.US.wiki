## Contents
1. [Installation](#install)
2. [FloWave.US Requirements](#FloWaveRequire)
3. [FloWave.US Source Code](#Source)
4. [Testing Source Code](#testbuild)
5. [Screen Capture Specifications](#screencapture)

***

<a name="install"></a>
## Installation
1. CLICK the green "**Clone or download**" button.   
2. SELECT the "**Download ZIP**" option to download the latest program release.   
3. SAVE the unpacked source code files into a folder directory of your choosing.  
4. OPEN **MATLAB** and set the working directory to the location of your downloaded files.   
5. TYPE `FloWaveUS` into the MATLAB command prompt to run the program. 
  * Assumes an ultrasound screen setup file exists.

***

<a name="FloWaveRequire"></a>
## FloWave.US Requirements
FloWave.US Software Requirements:
* [MATLAB](https://www.mathworks.com/pricing-licensing.html?prodcode=ML&intendeduse=edu): version R2011b or newer 

If you are new to MATLAB, please visit the MathWorks site for [introductory tutorials](https://www.mathworks.com/help/matlab/getting-started-with-matlab.html). 

***

<a name="Source"></a>
### FloWave.US Source Code
The FloWave.US Source Code folder contains the following _m-files_ (MATLAB Script Files):  
* **FloWaveUS** - primary commands to analyze ultrasound blood flow data  
* **UsSetup** - primary commands to calibrate FloWave.US to a specific ultrasound scanner screen configuration  
* **BMode** - primary commands to measure vessel diameter in brightness-mode (B-Mode) ultrasound recordings  

The **FloWaveUS** m-file requires the following _functions_ be present in the MATLAB path for operation:  
* **FigureLoopingFcn** - loops through the individual video frames allowing the operator to define the video start frame.  
* **FrameCalibrate** - converts pixels to units of interest (e.g. velocity, time, distance)  
* **GapInterpolate** - creates a composite time-series of blood velocity data using a linear interpolation scheme  
* **VesselROI** - interactively selects a rectangular region of interest (ROI) around the imaged vessel  
* **AutoDiameter** - measures the vessel diameter within the selected ROI  
* **Imgaussian** - applies a Gaussian image filter to enhance vessel edges (called in AutoDiameter function; written by [Dirk-Jan Kroon](https://www.mathworks.com/matlabcentral/fileexchange/25397-imgaussian) - see associated third party license)  
* **GInputc** - adapts the ginput cursor properties (written by [Jiro Doke](https://www.mathworks.com/matlabcentral/fileexchange/38703-custom-ginput) - see associated third party license)   

***

<a name="testbuild"></a>
## Testing Source Code
After downloading the FloWave.US source code, we recommend you analyze the [demonstration videos]  (https://github.com/ccoolbaugh/FloWave.US/tree/master/Demo "Demo") to get familiar with the software functions and to ensure FloWave.US will work with your computer system. 

The following video recording files are provided: 
* **DemoMuscleContraction.mov**: duplex ultrasound video recorded in the lower leg during a 1-s muscle contraction experiment - a test case for the main *FloWaveUS.m* program or to practice creating ultrasound screen setting files with *UsSetup.m*. Start frame = #361. Vessel Diameter = 0.34 cm.  
* **DemoBMode.mov**: B-Mode ultrasound video recorded in the upper arm at rest - a test case for the vessel diameter measurement program *BMode.m*.  
* **GELogiqBookeDefault.mat**: ultrasound screen settings file for a General Electric Logiq Book e ultrasound scanner - this file is needed to analyze the muscle contraction demo video.  

***

<a name="screencapture"></a>
## Screen Capture Specifications
**FloWave.US** analyzes digital video recordings of duplex or brightness mode (B-Mode) ultrasound screen captures. 

For the best results, the screen capture should meet the following requirements:  
* **High Definition Acquisiton**: video recordings of the ultrasound screen should be acquired at a mininmum sampling rates of 30 frames per second.  
* **View of On-Screen Scales**: screen captures must include the manufacturer's calibration scales (e.g. velocity, distance, time) to convert pixels into the units of interest. 
* **Complete View of Ultrasound Screen**: screen captures must include the complete B-mode or duplex image and not be cropped. 
* **MATLAB Compatible Video File**: digital video files must be saved/converted to an AVI or MOV format.  
  * Windows 7 or later: AVI or MOV  
  * Macintosh: MOV only  
* **Removal of On-Screen Calculations/Markings**: on-screen calculations (e.g. cardiac cycle gates) should be turned off during the video recording to avoid obstructing the view of the B-Mode or duplex image. 

### Screen Capture Video Recording Equipment
Video recording equipment can typically be connected to the ultrasound scanner's video output or composite output port. 

Screen captures acquired with the following equipment have been used successfully with FloWave.US: 
* [Sony DVD Recorder (VRD-MC6)] (https://esupport.sony.com/US/p/model-home.pl?mdl=VRDMC6 "Sony DVD Recorder")  
* [Startech Video Capture Device (USB3HDCAP)](https://www.startech.com/AV/Converters/Video/usb-3-0-video-capture-device-hdmi-dvi-vga~USB3HDCAP "Startech USB")  

_Please submit a [comment](https://github.com/ccoolbaugh/FloWave.US/issues/11) if you find success using a different type of recording equipment so we can keep the above list up to date._ 

### Video Converter / Editing Software
We use the [WinX HD Converter Deluxe software](https://www.winxdvd.com/hd-video-converter-deluxe/) to convert our DVD video recording files to a video type compatible with MATLAB. 

Other software can be used; however, the final video type (i.e. video codec) must be [supported by your computer's version of MATLAB](https://www.mathworks.com/help/matlab/import_export/supported-video-file-formats.html). 

Please visit the DVD Video Conversion guide for more information about formatting DVD screen capture recordings to digital videos for MATLAB. 