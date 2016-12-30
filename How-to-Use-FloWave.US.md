## Contents
1. [MATLAB Basics](#Matlab)
2. [Creating Custom Screen Capture Settings (**UsSetup.m**)](#UsSetup)  
i. [Brightness Mode (B-Mode) Recordings](#BModeSetup)  
3. [FloWave.US Operation (**FloWaveUS.m**)](#FloWave)  
i. [Starting FloWave.US](#StartFloWave)   
ii. [Set Pixel Scaling Factors](#PixelScale)    
iii. [Select the Video Start Frame for the Video](#StartFrame)  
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

The _Current Folder Menu Bar_ lists the folder location MATLAB is actively referencing.At startup, the default location is "Documents/MATLAB".  

![MatlabHome_Path](https://cloud.githubusercontent.com/assets/13425133/21555897/f1962e0c-cde1-11e6-80cd-69d53e447cfa.png)  

To run a m-file or function, the file **must** be in the MATLAB folder location or added to the MATLAB **path**. Click on the "green arrow - folder" button to browse to a new folder location. 

The _Current Folder_ display on the left of the home screen displays the contents of the reference folder.  
 ![MatlabHome_CurrentFolder](https://cloud.githubusercontent.com/assets/13425133/21555894/eb1dd5f2-cde1-11e6-87a4-eade940021c3.png)  
 
Right click on a folder and select "Add to Path" option to allow MATLAB to reference the folder's contents.  

**NOTE:** Result files created by FloWave.US will be listed in the current folder when the analysis is completed.  

Commands, input, or file names can be entered into the _Command Window Prompt_.  
![MatlabHome_Command](https://cloud.githubusercontent.com/assets/13425133/21555890/e4eafb10-cde1-11e6-8535-22caf2ef6f0f.png)  

Statements can be typed after the >> symbol. After you type a command, press "ENTER" to execute the instruction. Casing, spelling, and spaces are important when entering commands. Additional characters or spaces will result in an error. When entering filenames, be sure to include the file type extension (e.g. ".csv", ".xls", ".jpg").  

If the >> symbol is not visible, the code may be processing data. You can check the status of the code ("BUSY", "PAUSED", "READY") in the status bar in the lower left side of the screen.  

![MatlabHome_Status](https://cloud.githubusercontent.com/assets/13425133/21555901/f5f66246-cde1-11e6-9965-4ce711e350ba.png)  
   
If the program is paused, the user must hit a key on the keyboard for the program to advance to the next phase.  

To exit MATLAB, click on the close box ('X') in the MATLAB desktop. If you enter an incorrect command or wish to restart the program, you can exit at anytime by pressing "ctrl+C". Restart the program by entering the m-file name in the command window.   

For more detailed instructions about using MATLAB, please refer to tutorials available at [Mathworks](www.mathworks.com).  

***

<a name="UsSetup"></a>
# Creating Custom Screen Capture Settings
FloWave.US can analyze digital video recordings of duplex or B-mode ultrasound screen captures, but the program requires information about the video screen resolution and the ultrasound screen configuration (i.e. position of the B-mode image, position of the Doppler pulse wave spectrum, color of the Doppler pulse wave spectrum) to produce accurate results.  

We recommend creating a custom screen capture setting file for each ultrasound scanner and experiment to account for possible differences in scale placement or probe settings.  

## Basic Operation
1. Open Matlab.  
2. Add the FloWave.US Source Code folder to the Matlab **path**.  
3. Type `UsSetup` in the command prompt and press enter.  
  * Follow the instructions displayed in the command prompt window to create the custom screen settings file.
4. Save/Move the screen settings file to the Source Code folder for future reference by FloWave.US.  

![UsSetup_BasicGIF](https://cloud.githubusercontent.com/assets/13425133/21557035/35feb55a-cdec-11e6-840a-404753063760.gif)  

## Setting Scale Positions
UsSetup defines the location of the ultrasound manufacturer scales. The position of these scales depends on the screen capture video resolution. Choosing the B-mode or Duplex option will determine the number/type of scale position region of interests (ROIs) that need to be defined. B-mode requires only the position of the distance scale. Duplex requires the position of the velocity, time, and distance scales.   

ROIs should be selected to include as much of the scale and its markings as possible to improve the pixel level scaling performed in FloWave.US.  

1. Enlarge the ultrasound screen capture image to view the scale positions.  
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
UsSetup defines the location of the Doppler Pulse Wave Spectrum Data. Care should be taken when selecting this ROI to include the entire range of all possible blood velocity values. Cropping the time scale or velocity scale will result in missed data and inaccurate blood velocity measurements in FloWaveUS.m. Inclusion of scale tick marks (i.e. time, velocity) will result in errors when measuring blood velocity.  

1. Enlarge the figure to view the ultrasound screen capture.  
2. When you move the mouse, a magenta cursor will move over the figure.  
  * Move the cursor to the **upper left corner** of the Doppler Pulse Wave Spectrum area and click the left mouse button.  
  * Move the cursor to the **lower right corner** of the Doppler Pulse Wave Spectrum area and click the left mouse button.  
  * **NOTE:** The complete velocity and time range of the Doppler Pulse Wave Spectrum must be selected to avoid errors in the blood velocity measurements.  
4. Review the figure of the selected ROI.  
5. Type 'y' if the Doppler Pulse Wave Spectrum ROI was selected correctly or type 'n' to repeat the selection process.  

![UsSetup_Pulse](https://cloud.githubusercontent.com/assets/13425133/21559240/4985f468-ce0e-11e6-863d-835319d6f578.gif)  

## Setting the Zero Velocity Color Profile  
FloWave.US measures blood velocity by detecting the color profile of velocity pixels in the Doppler pulse wave spectrum. Some ultrasound scanners use a baseline to indicate the zero velocity position in the Doppler pulse wave spectrum. If a zero velocity baseline exists, the color of the line must be identified to avoid errors during the blood velocity measurement. If your ultrasound scanner does not use a zero velocity position, this step can be skipped.  
  
1. Enlarge the ultrasound screen capture image to view the pulse wave data.  
2. When you move the mouse, a teal cursor will move over the figure.  
3. Click on 5 positions on the baseline (shown in the example as a yellow horizontal line) to define the color profile associated with zero velocity.  
  * **Note:** Vary the color positions to allow for a broad color profile range.  
  * **Note:** Be careful to not deviate the vertical position of the cursor as blurred pixels may distort the selected color. The selected cursor positions are displayed in the upper left corner of the figure in a yellow box as a reference.  
4. The average red, green, blue pixel values for the 5 selected points are displayed in the command prompt. This value can be stored as a reference should errors occur with the velocity values measured with FloWave.US.  
5. Type 'y' if the color profile is correct or type 'n' to repeat the process.  

![UsSetup_Zero](https://cloud.githubusercontent.com/assets/13425133/21559516/26e21e6e-ce13-11e6-926e-23791d44e25d.gif)  

## Setting the Blood Velocity Pixel Color Profile  
FloWave.US uses the color profile of the pixels in the Doppler pulse wave spectrum to recreate the blood velocity time series. Two options are available to define the color profile of the pulse wave spectrum pixels: TAMean or Raw.  

**TAMean** should be used if the ultrasound screen capture displays a real-time color overlay calculation (e.g. Time Averaged Mean velocity) on the pulse wave spectrum. Our GE Logiq Book e ultrasound scanner, displays the TAMean calculation as a teal line over the gray pulse wave spectrum (as seen in the Demo Muscle Contraction video). The default color detection threshold used in FloWave.US can be tested with your video. If the default does a poor job, the color threshold can be redefined.  

**Note:** The zero velocity baseline color is removed from the image to prevent velocity measurement errors. These gaps in the data are corrected with a linear interpolation scheme in FloWave.US after the pixel colors are detected.  

1. A figure of TAMean velocity data detected with the default color threshold is displayed.  
  * **Note:** The data extraction displays the intensity of the pixels not the recreated time series. If the waveforms are sparsely populated, the velocity time series will be difficult to recreate.  
2. Type 'y' if the default settings are appropriate or type 'n' to select a new color profile.  
3. Enlarge the figure to view the pulse wave data.  
4. When you move the mouse, a red cursor will move over the figure.  
5. Click on 10 positions on the calculated TAMean velocity (shown as the teal line) to define the color profile.  
  * **Note:** Click on various positions with blurring to allow for a broad color profile threshold.  
6. A figure of the extracted pixel intensities based on the new TAMean color threshold is displayed. The TAMean color ratios are also displayed in the command window as a reference.  
7. In the menu, you can choose to keep the "new" or the "default" parameters or to "repeat" the selection process.  

![UsSetup_TAMean](https://cloud.githubusercontent.com/assets/13425133/21569667/909b7bc2-ce84-11e6-8e4f-87f947c9b661.gif)  

**Raw** should be used if the ultrasound screen capture displays a gray scale or black/white scale of the Doppler pulse wave spectrum. For this case, FloWave.US searches for pixels within a set gray scale threshold. If the default gray scale threshold does not work well, you can choose a new threshold.   

**Note:** When using the raw velocity option in FloWave.US, the zero velocity baseline is removed after the detection of the pixel colors and before the calculation of the velocity time series.    

1. A figure of pulse wave spectrum detected with the default gray scale threshold is displayed.  
  * **Note:** The data extraction displays the intensity of the pixels not the recreated time series. If the waveforms are sparsely populated, the velocity time series will be difficult to recreate.  
2. Type 'y' if the default settings are appropriate or type 'n' to select a new color profile.  
3. A series of figures will be displayed showing the original image (top) and the detected pulse wave spectrum (bottom) according to different gray scale thresholds.  
  * Write down the threshold that best detects the pulse wave spectrum.  
  * The default gray threshold is 30.  
5. Type the new gray threshold value into the command window prompt and press enter.  

![UsSetup_Raw](https://cloud.githubusercontent.com/assets/13425133/21569866/579cdb84-ce86-11e6-8484-ae86fa8754ee.gif)  

## Saving Custom Screen Settings  
New screen setting files are saved as a MATLAB file (.mat file extension). This _.mat_ file is loaded at the start of FloWaveUS.m and used to tell the program the location of the calibration scales and expected color profile for the pulse wave spectrum. Setting files can have unique names; however, the name should not include spaces.  

1. Type the desired filename into the command window prompt to save the screen settings file.  
  * **Note:** The filename must include the extension (*.mat).  
  * **Note:** The screen settings file must be stored in a folder referenced in the MATLAB path or an error will occur when typing the filename in FloWaveUS.   
2. To create a new screen settings file, type `UsSetup` into the command window prompt.  

![UsSetup_Save](https://cloud.githubusercontent.com/assets/13425133/21569921/bdfb4104-ce86-11e6-8390-b4306b62318b.gif)  

***

<a name="BModeSetup"></a>
## Brightness Mode (B-Mode) Recordings  
The following video demonstrates how to create a custom screen setting file for a B-mode video recording:  

![UsSetup_BMode](https://cloud.githubusercontent.com/assets/13425133/21573373/4358d2ea-cea9-11e6-85ec-d0e0c3bf3b0b.gif)    

***

<a name="FloWave"></a>
# FloWave.US Operation (**FloWaveUS.m**)
FloWaveUS.m contains the primary commands needed to measure blood velocity and vessel diameter to calculate blood flow and other vascular health parameters. The main features of FloWave.US include: blood velocity measurement, semi-automated vessel diameter measurement, and beat-to-beat analysis of velocity, blood flow, and shear rate.  

**Disclaimer:** The accuracy of FloWave.US is highly susceptible to the quality of the ultrasound screen capture images. Careful selection of ultrasound settings (e.g. pulse repetition frequency, diameter zoom, probe frequency, etc.) is vital to increase the amount of information contained in the screen capture pixels and reduce error in the final calculated results. Motion artifacts due to probe movements or experimental conditions (e.g. muscle contractions) will also negatively impact the measurements.  

<a name="StartFloWave"></a>
## Starting FloWave.US  
1. Open MATLAB.  
2. Add the Source Code folder to the MATLAB path.  
3. Type `FloWaveUS` in the command window prompt and press enter.  
  * You will see instructions displayed in the command window prompt to help guide you throughout the analysis program.  
4. Type the UsSetup file name (e.g. Settings.mat) in the command window prompt to load the ultrasound screen settings.  
5. Choose the file director that contains the video you would like to analyze.  
  * Browse for the folder and click Open when at the appropriate folder location. Do not click on an individual video file.  
6. Type the filename and extension (e.g. Resting1.mov) of the video to be analyzed and press enter.  
7. Inspect the first frame of the video and type the maximum value in the Doppler pulse wave time scale in the command prompt.  
  * In the demo video, the maximum time value is 6 seconds. This is the amount of time required for the Doppler pulse wave spectrum to update to a completely new data set.  

![FloWave_Start](https://cloud.githubusercontent.com/assets/13425133/21573452/0fe07340-ceaa-11e6-97d3-2d3d43c8661d.gif)  
  
<a name="PixelScale"></a>
## Set Pixel Scaling Factors
Interactive pixel scaling allows FloWave.US to adapt to different ultrasound settings (e.g. pulse repetition frequency, Doppler sweep speed, or diameter zoom) that may change during an experiment. FloWave.US will present an image of the on-screen calibration scale (e.g. velocity, time, diameter). The user will click on 2 points representing the extremes of the scale and enter a scaling factor between the points into the command prompt. The calibration function will calculate the scaling factor to convert the number of pixels into the unit of interest.  

1. Enlarge the figure to better view the scale markings.  
2. When you move the mouse, you will see a red cursor.  
3. Align the cursor with a scale marking and click the left mouse button. Repeat this step to select a scale marking at the opposite side of the scale.  
  * **Note:** Click on scale positions that are far apart. Choosing extreme positions will increase the number of pixels used in the calculation of the scaling factor.  
4. A menu will appear on the left corner of the screen asking for the direction of the scale ("Vertical" or "Horizontal"). Click on the appropriate option and minimize the figure.  
5. Type the scaling factor into the command prompt and press enter.  
  * **Note:** The scaling factor is the value between the selected scale markings. For example, if you selected velocity position of -20 and 60 cm/s, the scaling factor would be 80. Enter only the integer value - the units are not needed.  
6. Repeat the calibration steps for each figure/scale.  
7. After the third scale, you can repeat the calibrations if needed (e.g. an incorrect scaling factor was entered). Type 'y' or 'n' into the command prompt to either repeat the calibrations or advance to the next step in the code, respectively.  

![FloWave_Scales](https://cloud.githubusercontent.com/assets/13425133/21573493/9f99b6f4-ceaa-11e6-97a6-742c8227d2cd.gif)  

<a name="StartFrame"></a>
## Select the Start Video Start Frame  
To expedite processing, FloWave.US samples information only when the Doppler pulse wave spectrum displays new content (i.e. the duration of the Doppler sweep speed). In the provided muscle contraction demo video, the pulse wave spectrum updates every 6 seconds, the video frame rate is 30 frames per second, and the number of video frames between complete screen updates is 180 frames (30 frames per second x 6 seconds per update). Thus, FloWave.US extracts data on the first video frame and advances 180 frames before extracting the next set of data (i.e. 1, 181, 361, 541, etc.).  

Due to this processing method, the selection of the video start frame is essential to reducing error. Many video editing programs, however, only enable videos to be cropped to a certain time point rather than a specific video frame. To refine the video editing, we designed the following portion of the FloWave.US code to allow the user to visualize the individual frames of the video and choose the precise start frame.  

**Note:** The start frame should be selected to include a complete update of the Doppler pulse wave spectrum. We recommend testing the demo video (DemoMuscleContraction.mov) to see how the pulse wave data looks around frame # 350-370. For this video, we would use a start frame of #361.  

1. The following message is displayed in the command window prompt prior to the first frame selection: _"An animation of the video frames will be displayed. Press the spacebar to stop the video at the desired start frame (i.e. a full pulse wave update). Paused. Press any key to continue."_  
2. Press a key on the keyboard to start the animated video.  
3. An animated figure will be displayed. The figure will increment through each video frame and update the frame number in the title of the figure.  
4. Press the spacebar to stop the animation when the screen shows a complete update of the pulse wave data.  
  * **Note:** Enlarge the figure to better visualize the Doppler pulse wave spectrum. If the screen is updating from left to right, you can check for blurring on the left most side of the screen (an indication the video overlapped and was stopped too late).  
5. The start frame selected will be displayed in the command prompt.  
6. Type 'y' if the correct frame was selected or 'n' to repeat the frame selection process (as many times as needed).  

![FloWave_Frame](https://cloud.githubusercontent.com/assets/13425133/21574042/c29da960-ceb1-11e6-8f19-3676d3cef4e3.gif)  

<a name="Velocity"></a>
## Set Blood Velocity Event Markers
In this section of the program, the operator uses an interactive cursor to define time points in the velocity time series associated with specific events. It is also helpful to use this tool to mark sections where the velocity time series experiences a change in waveform shape (e.g. biphasic to triphasic) or waveform frequency (e.g. during exercise).  

Time points identified in this portion of the program are also used to determine the video frame used for vessel diameter measurement. If the time point is associated with probe movement or a period of time when the vessel walls are not clearly visible (e.g. during cuff occlusion), it may be difficult to select an ROI around the vessel.  

1. Select the velocity color extraction method: TAMean (automated color overlay) or Raw (gray scale pulse wave data) in the menu.  
  * **Note:** The velocity color extraction method must match the color profile method chosen when creating the ultrasound screen settings file in UsSetup.m.  
2. Enlarge the figure of the composite velocity time series will be displayed.  
3. Use the mouse cursor to click on the data at points associated with the **end of a data section**. Press enter when you have selected the final time point for the data set. The figure will automatically close.    
  * **Example:** Baseline = time 0 - 30 s; Muscle Contraction = time 30 - 32 s; Recovery = 32-60s. You would click 3 times @ t = 30 s, t = 32 s, and t = 60 s resulting in 3 data epochs.  
  * **Note:** The time point selected must be within the data set. For example, if the total number of data points is 1000, you should be careful not to select a data point at 1001 on the x axis. If a point outside the data range is selected, an error will occur stopping the program.  
  * **Note:** The cursor logs only the x axis position not the y axis; therefore, you can move the cursor anywhere along the y scale during the time point selection.  
4. Check the number of selected epochs (displayed on the command prompt) agrees with the number of mouse clicks made in the figure.  
5. A series of figures will be displayed to show the portions of velocity data included in each time period or epoch.  
  * Inspect the figure to determine if each epoch was selected correctly (hit a key to advance to the next figure).  
  * Type 'y' or 'n' to indicate the number of epochs was correct.  
    * If 'y', the program will advance to the next analysis step.  
    * If 'n', repeat selection of the time event markers. This step can be repeated as many times as needed.  

![FloWave_Epoch](https://cloud.githubusercontent.com/assets/13425133/21574224/e50a7cfa-ceb4-11e6-9d65-090d6b7408e1.gif)  
 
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
