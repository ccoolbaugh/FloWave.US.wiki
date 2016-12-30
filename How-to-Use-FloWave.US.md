## Contents  
1. [Starting FloWave.US](#StartFloWave)   
2. [Set Pixel Scaling Factors](#PixelScale)    
3. [Select the Video Start Frame for the Video](#StartFrame)  
4. [Set Blood Velocity Event Markers](#Velocity)  
5. [Measuring Vessel Diameter](#Diameter)  
6. [Beat-to-Beat Analysis](#Beat)  
7. [Data Summary](#Data) 

3. [Measuring Vessel Diameter in B-Mode Recordings (**BMode.m**)](#BMode)  
4. [Error/Bug Reporting](#Bugs)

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
