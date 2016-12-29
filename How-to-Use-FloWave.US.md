## Contents
1. [MATLAB Basics](#Matlab)
2. [Creating Custom Screen Capture Settings (**UsSetup.m**)](#UsSetup)  
i. [Brightness Mode (B-Mode) Recordings](#BModeSetup)  
3. [FloWave.US Operation (**FloWaveUS.m**)](#FloWave)  
i. [Starting FloWave.US](#StartFloWave)   
ii. [Set Pixel Scaling Factors](#PixelScale)    
iii. [Select the Start Frame for the Video](#StartFrame)  
iv. [Set Blood Velocity Event Markers](#Velocity)  
v. [Measuring Vessel Diameter](#Diameter)  
vi. [Beat-to-Beat Analysis](#Beat)  
vii. [Data Summary](#Data) 
3. [Measuring Vessel Diameter in B-Mode Recordings (**BMode.m**)](#BMode)  
4. [Error/Bug Reporting](#Bugs)

***

<a name="Matlab"></a>
# MATLAB Basics
MATLAB is an interactive program for numerical analysis and data visualization. 

The following is a basic view of MATLAB when the program is first opened (your view may differ depending on your default preferences): 

![MatlabHome](https://cloud.githubusercontent.com/assets/13425133/21555886/d8c0290a-cde1-11e6-91a7-fce157658616.png)  

The _Current Folder Menu Bar_ lists the folder location MATLAB is actively referencing. 

![MatlabHome_Path](https://cloud.githubusercontent.com/assets/13425133/21555897/f1962e0c-cde1-11e6-80cd-69d53e447cfa.png)  

At startup, the default location is "Documents/MATLAB". To run a m-file or function, the file **must** be in the MATLAB folder location or added to the MATLAB **path**. Click on the "green arrow - folder" button to browse to a new folder location.

The _Current Folder_ display on the left of the home screen displays the contents of the reference folder.  
 ![MatlabHome_CurrentFolder](https://cloud.githubusercontent.com/assets/13425133/21555894/eb1dd5f2-cde1-11e6-87a4-eade940021c3.png)  
 
Right click on a folder and select the "Add to Path" option to allow MATLAB to reference a folder's contents.  

**NOTE:** Result files created by FloWave.US will be listed in the current folder when the analysis is completed.  

The _Command Window Prompt_ is the main area to enter commands, input, or run functions in MATLAB.  
![MatlabHome_Command](https://cloud.githubusercontent.com/assets/13425133/21555890/e4eafb10-cde1-11e6-8535-22caf2ef6f0f.png)  
  Statements can be typed after the >> symbol. After you type a command, press "ENTER" to execute the instruction.  

Casing, spelling, and spaces are important when entering commands. Additional characters or spaces will result in an error. When entering filenames, be sure to include the file type extension (e.g. ".csv", ".xls", ".jpg").  

If the >> symbol is not visible, the code may be processing data. You can check the status of the code ("BUSY", "PAUSED", "READY") in the status bar in the lower left side of the screen.  
![MatlabHome_Status](https://cloud.githubusercontent.com/assets/13425133/21555901/f5f66246-cde1-11e6-9965-4ce711e350ba.png)  
   
If the program is paused, the user must hit a key on the keyboard for the program to advance to the next phase.  

To exit MATLAB, click on the close box ('X') in the MATLAB desktop. If you enter an incorrect command or wish to restart the program, you can exit at anytime by pressing "ctrl+C". Restart the program by entering the m-file name in the command window.   

For more detailed instructions for how to use MATLAB, please refer to tutorials available at [Mathworks](www.mathworks.com).  

***

<a name="UsSetup"></a>
# Creating Custom Screen Capture Settings
FloWave.US can analyze digital video recordings of duplex or B-mode ultrasound screen captures, but the program requires information about the video screen resolution and the ultrasound screen configuration (i.e. position of the B-mode image, position of the Doppler pulse wave spectrum, color of the Doppler pulse wave spectrum) to produce accurate results.  

We recommend creating a custom screen capture setting file for each ultrasound scanner and experiment to account for possible differences in scale placement or probe settings.  

## Basic Operation
1. Open Matlab.  
2. Add the FloWave.US Source Code folder to the Matlab **path**.  
3. Type `UsSetup` in the command prompt and press enter.  
* Follow the instructions displayed in the command prompt window to create the custom screen settings ("Settings.mat") file.  
4. Save/Move the screen settings file to the FloWave.US Source Code folder for future reference by the FloWaveUS.m program.  
![UsSetup_BasicGIF](https://cloud.githubusercontent.com/assets/13425133/21557035/35feb55a-cdec-11e6-840a-404753063760.gif)  

## Setting Scale Positions
The first phase of UsSetup.m is to define the location of the ultrasound manufacturer scales. The position of these scales depends on the screen capture video resolution. Choosing the B-mode or Duplex option will determine the number/type of scale position region of interests (ROIs) that need to be defined. B-mode requires only the position of the distance scale. Duplex requires the position of the velocity, time, and distance scales.   

ROIs should be selected to include as much of the scale and its markings as possible to improve the pixel level scaling performed in FloWave.US.  

1. Enlarge the figure to view the scale positions on the ultrasound screen capture image.  
2. When you move the cursor, a colored cursor will move over the figure. The color of the cursor changes according to the scale type:  
* Green = Velocity  
* Red = Time  
* Yellow = Distance  
3. Click on 2 points on the image to define a rectangular ROI around the scale.  
* Move the cursor to the **upper left corner** of the scale and click the left mouse button.  
* Move the cursor to the **lower right corner** of the scale and click the right mouse button.  
* After selecting the ROI, the cursor color will update to indicate selection of the next scale.  
4. Repeat the ROI selection process if needed.  
5. Review the selected ROIs for each scale. Press a key to advance through the figures.  
6. Type a 'y' into the command prompt if the scale positions are correct or a 'n' to repeat ROI selection.  

![UsSetup_Scales](https://cloud.githubusercontent.com/assets/13425133/21557208/77c10342-cdee-11e6-9b5a-bf152efb75f2.gif)  

## Define the Doppler Pulse Wave Spectrum ROI  
The second phase of UsSetup is to define the location of the Doppler Pulse Wave Spectrum Data. Care should be taken when selecting the ROI to include the entire dynamic range of all possible blood velocity values to avoid missing data during the blood velocity measurement step in FloWave.US. Inclusion of scale tick marks (i.e. time, velocity) will result in errors when measuring blood velocity.  

1. Enlarge the figure to view the ultrasound screen capture.  
2. When you move the mouse, a magenta cursor will move over the figure.  
* Move the cursor to the **upper left corner** of the Doppler Pulse Wave Spectrum area and click the left mouse button.  
* Move the cursor to the **lower right corner** of the Doppler Pulse Wave Spectrum area and click the left mouse button.  
* **NOTE:** The complete dynamic range and time range of the Doppler Pulse Wave Spectrum must be selected to avoid errors in the blood velocity measurements.  
4. Review the figure of the selected ROI.  
5. Type 'y' if the Doppler Pulse Wave Spectrum ROI was selected correctly or type 'n' to repeat the selection process.  




To adapt to a variety of ultrasound scanners and experimental conditions, a custom screen capture setting file must be created  

***

<a name="BModeSetup"></a>
## Brightness Mode (B-Mode) Recordings  
The following video demonstrates how to create a custom screen setting file for a B-mode video recording:  


<a name="FloWave"></a>
# FloWave.US Operation (**FloWaveUS.m**)

<a name="StartFloWave"></a>
## Starting FloWave.US

<a name="PixelScale"></a>
## Set Pixel Scaling Factors

<a name="StartFrame"></a>
## Select the StartFrame for the Video

<a name="Velocity"></a>
## Set Blood Velocity Event Markers

<a name="Diameter"></a>
## Measuring Vessel Diameter

<a name="Beat"></a>
## Beat-to-Beat Analysis

<a name="Data"></a>
## Data Summary


<a name="BMode"></a>
# Measuring Vessel Diameter in B-Mode Recordings

<a name="Bugs"></a>
# Error/Bug Reporting
