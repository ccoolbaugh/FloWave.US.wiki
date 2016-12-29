## Contents
1. [MATLAB Basics](#Matlab)
2. [Creating Custom Screen Capture Settings (**UsSetup.m**)](#UsSetup)  
i. [Brightness Mode (B-Mode) Recordings](#BModeSetup)  
ii. [Duplex Mode Recordings ](#DuplexSetup)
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

Be careful not to include additional characters in response to an on-screen prompt. If you enter an incorrect command, you can exit the program by pressing "ctrl+C". When entering filenames, be sure to include the file type extension (e.g. ".csv", ".xls", ".jpg").  

If the >> symbol is not visible, the code may be processing data. You can check the status of the code ("BUSY", "PAUSED", "READY") in the status bar in the lower left side of the screen.  
![MatlabHome_Status](https://cloud.githubusercontent.com/assets/13425133/21555901/f5f66246-cde1-11e6-9965-4ce711e350ba.png)  
 
If the program is paused, the user must hit a key on the keyboard for the program to advance to the next phase.  

To exit MATLAB, click on the close box ('X') in the MATLAB desktop.  

For more detailed instructions for how to use MATLAB, please refer to tutorials available at [Mathworks](www.mathworks.com).  

***

<a name="UsSetup"></a>
# Creating Custom Screen Capture Settings

<a name="BModeSetup"></a>
## Brightness Mode (B-Mode) Recordings

<a name="DuplexSetup"></a>
## Duplex Mode Recordings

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
