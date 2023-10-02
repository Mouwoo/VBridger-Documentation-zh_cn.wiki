# Quick Start
Open the app via Steam. 
Windows Defender may ask you to allow the app to use your internet, make sure it is allowed on Public networks or it won’t be able to connect to your phone to receive tracking data.

![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/132526451/cd1fd177-aa34-4d18-846c-b6c88117dcca)


When booting up with the standard version it should look something like this:
![53b37bcfb045146a26ded3585f9bf4a7](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/38cde6a9-9188-406b-a61e-fbbc8ce876ca)
If your rigger has provided you a custom settings file, click Load to bring up a menu to select it. Be aware if the Outputs parameter list on the right is empty, then a file failed to load, and you will need to load a settings file by clicking Load.

### Starting Face Tracking
VBridger currently supports the following facial tracking methods:

On Iphone we support:
* iFacialMocap
* FaceMotion3d
* VtubeStudio

On Android we support:
* VtubeStudio
* Meowface

On PC with a webcam we support:
* Mediapipe
* Nvidia Tracking(with the Vtube Studio DLC)

Select the tracking method you wish to use. If using Iphone tracking you will need to get your phone's IP Address. Then click Connect or Start
![8efae93cad4670fe4363c5af137f1175](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/6e4e31f5-3698-4597-b5ea-38cad20f9f58)

### Connect To VTube Studio
In order to connect to Vtube Studio, you must first enable the API in the Vtube Studio Settings here:
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/199ef1df-9c81-4f5b-aca0-dc8369075353)

In VBridger, There should be a a Vtube Studio client listed as available.
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/6a43cdbf-f5ec-4903-8e56-b1efb26f75c4)
Click connect.

If this is the first time connecting, in Vtube Studio a popup will appear requesting verification.
![a0a4a2ac24cb4bbc2c64cb6f16e115cd](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/f045abfe-59fd-42cd-9c52-635334aa6895)

Click Allow.
Congratulations! VBridger should now function!

###  

## Basic UI
The app is separated into 4 sections.
![d75773cbd778838aa14afa45438fd4ff](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/fcfe37e3-cfe2-439a-98aa-6c71cacd248b)

<ol type="A">
  <li>Is devoted to inputs received from any form of tracking.</li>
  <li>Loads and saves files and shows the facial preview.</li>
  <li>Is devoted to the output parameters sent to connected apps</li>
  <li>handles connecting to input and output devices</li>
</ol>

The Editor DLC moves things around a bit but is largely the same layout:
![2c811a667dd7575887f46655f24576ec](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/e21108c3-d1c4-48f8-9bd3-1fc104a60595)


# Input Area
