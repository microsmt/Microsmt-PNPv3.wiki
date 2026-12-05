# Introduction
1. After completing the frame and electrical assembly, this document tells us how to complete the OpenPnP software setup, with the goal of getting the PNP ready to work properly.
2. Before you are fully familiar with OpenPnP, please follow our manual to debug your PNPv3. Do not try to configure OpenPnP from scratch, and there is no need to refer to the Issues and Solutions Tab. If you encounter a problem you cannot understand, the best solution is to ask in our Discord community.
3. The video is a very important reference.https://youtu.be/P4USYtvl7yI
4. If your machine exhibits some hard-to-explain phenomena due to an improper shutdown, turning it off and on again will not restore it. Only by pressing the reset button on the motherboard to completely clear its memory will it return to its original normal state.

## Step 1  
1. Software version. 
* OpenPnP software is backward compatible, so please download and install the latest version of OpenPnP.

## Step 2
1.  Copy  Configuration Files . https://youtu.be/P4USYtvl7yI.  
* Connect your mainboard to the computer via USB, and the mainboard's SD card will appear on your computer. All the accessories are saved on the SD card. If you cannot find them, please email me to request them.

## Step 3
1.  Select Camera  . https://youtu.be/P4USYtvl7yI.  
* Due to bandwidth limitations, the two cameras cannot use the same USB hub. Therefore, you should connect the other devices and one camera to the same USB hub, and connect the other camera directly to the computer. The camera is custom, with a fixed frame rate of 30 fps that is independent of exposure.

## Step 4
1.  Select serial port  . https://youtu.be/P4USYtvl7yI

## Step 5
1.  Attempt to return to zero   . https://youtu.be/P4USYtvl7yI.  
 * If it fails, there may be two reasons. The first is that the camera's focus is incorrect and the coordinates cannot be seen clearly. If this is the reason, please complete step 6 first. The second reason may be that the diameter calculated from the factory configuration data differs too much from 1 mm, making it impossible to recognize the homing coordinates. If this is the reason, please complete step 10 first.

## Step 6
1.  Adjusting the Focus  of the Top Camera  . https://youtu.be/P4USYtvl7yI. \
* Both cameras are manually focused. Please use your fingers to rotate the lens directly until you can clearly see the text on the demo PCB on the computer screen. 
* Since the Z-axis cannot be 100% perfectly vertical, the nozzle’s XY coordinates will not be identical at every height. When calibrating the bottom camera, we need to lower the nozzle to the same elevation as the PCB. The same should apply when placing components afterward.
<img src="https://github.com/microsmt/picture/blob/main/pnpv3-D1106-1.jpg" width="800" alt="alt">

## Step 7
1.  Calculate the offset between the top camera and nozzle N1  . https://youtu.be/P4USYtvl7yI

## Step 8
1.  Calculate the offset between the top camera and nozzle N2   . https://youtu.be/P4USYtvl7yI

## Step 9
1.  Adjust N1 and N2 to the same zero point   . https://youtu.be/P4USYtvl7yI .\
* Every time you power on the machine, because the Z-axis motor's default homing direction is counterclockwise, you should ensure that the N2 motor is positioned lower than the N1 motor. If the N2 motor is positioned higher than the N1 motor, the light blocker will not block the optical path of the EESX672, and OpenPnP will not be able to recognize the Z home position. If N1 is lower than N2 due to an illegal power outage, please correct it by hand.
* Repeatedly adjust the height of the light blocker so that when the Z-axis homes, N1 and N2 are at almost the same height.
<img src="https://github.com/microsmt/picture/blob/main/pnpv3-D1106-2.jpg" width="400" alt="alt">

## Step 10
1.  Calculate the pixel length of the bottom camera   . https://youtu.be/P4USYtvl7yI

## Step 11
1.  Import  Demo board  v2.brd  . https://youtu.be/P4USYtvl7yI

## Step 12
1.  Set up automatic nozzle changing  . https://youtu.be/q9IG0EXroBk

#  Camera Lens Calibration
1.  Please refer to the video.  https://youtu.be/GvGhAD6_fjw
* Download and print the Calibration card here. Scale it down so that it is smaller than the demo board. https://github.com/microsmt/Microsmt-PNPv3/blob/main/Calibration%20card.png

#  Backlash compensation
1. Please refer to the video. https://youtu.be/S5SQE79FWlM
* Please read  [Backlash Compensation and Camera Calibration](https://github.com/microsmt/Microsmt-PNPv3/blob/main/Backlash%20Compensation%20and%20Camera%20Calibration.pdf).


#  Advanced Camera Calibration
1.  Please refer to the video. https://youtu.be/pxEjjD_eYbk
* Please read  [Backlash Compensation and Camera Calibration](https://github.com/microsmt/Microsmt-PNPv3/blob/main/Backlash%20Compensation%20and%20Camera%20Calibration.pdf).

