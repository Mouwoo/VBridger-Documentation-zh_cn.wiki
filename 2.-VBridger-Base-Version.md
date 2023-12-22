# UI Layout
The app is separated into 4 sections.
![d75773cbd778838aa14afa45438fd4ff](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/fcfe37e3-cfe2-439a-98aa-6c71cacd248b)

<ol type="A">
  <li>Is devoted to inputs received from any form of tracking.</li>
  <li>Loads and saves files. In the base version Brigit is here. In the Editor this is where parameters can be edited</li>
  <li>Is devoted to the output parameters sent to connected apps</li>
  <li>handles connecting to input and output devices</li>
</ol>

The Editor DLC is largely the same layout, but moves the face to the top left panel to make room for the equation editor in the middle.
![2c811a667dd7575887f46655f24576ec](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/e21108c3-d1c4-48f8-9bd3-1fc104a60595)


## A. Input Panel
![26ea345dfe353adc776ddb3c5b9a2746](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/e4eb9651-ea2d-4a60-a4bb-b43510007165)

The Input Panel is separated in two parts.\
The bottom shows the values for different input parameters. Clicking one will select it for editing it's Input Curve.\
The top is where you can edit the Input Curve either by selecting a preset or creating your own shape. 

Input curves effect the data before it reaches the parameters, allowing you to tune your inputs for your face. 
For example, parameters are created with the intended range being 0-1. Every face tracks differently, so you might not hit a full 1 value on a given input. By using curves, you can better tune VBridger to your face.

![](https://i.gyazo.com/bf4cbe761a76908bda8018e2909d60bd.gif)

Here, the Funnel value is only reaching .7 despite the actor doing their best to full Funnel their mouth. 
We can use curves to make their .7 a full 1 by adding a key and placing it near 1,.7. This means that when the actor (or you) would normally reach .7 with base tracking, it will instead reach a full 1. **The first value is what you want the second value to be. 1 is what we want .7 to be in this case.**
The curve works live, so you are able to fine tune the results.
## B. Standard Middle Panel
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/ec0bdb65-1735-4606-8081-0906bd1a9595)

Hit Save to save any changes made.\
Hit Load to load load a specific settings file.\
Bridgit will move along with all input values from facial tracking. 


## C. Output Panel
![77d5ea49ac9032cd495f9797e86733d6](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/876273d3-0ff8-4174-a181-3679c546aea1)

The upper part shows a list of all output parameters in the loaded VBridger file. Click to select one.\ 
The lower part  provides modifiers and the curve settings for the selected parameter.\

Delay staggers the parameter by a certain number of miliseconds.\

Smoothing is a basic Lerp smoothing between the current and new value.

Steps are for creating stepped parameters. Please see [here](#Steps).

![810f6b7a0e9c72d2b35e1ae6b1b4024d](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/09912eb2-df2b-4ac2-b96c-b5c1966c67c7)

When a modifier is is enabled, the parameter list displays an icon associated with that modifier.



## D. Connections

On the lower left, you are able to manage where you receive data from. Right now this supports multiple ARKit apps from both Iphone as well as PC. 
For iPhone there is Vtube Studio, Facemotion3D, and ifacialmocap. For webcam, you can use the NVidia face tracking plugin. You must download the NVidia webcam DLC for VTS in order to use this option. 

![8efae93cad4670fe4363c5af137f1175](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/6e4e31f5-3698-4597-b5ea-38cad20f9f58)
### iFacialMocap

Pairs with the iFacialMocap app on iPhone.

### FaceMotion3D

Pairs with the FaceMotion3D app on iPhone.

### MeowFace

Pairs with MeowFace on android.

### VTubeStudio

Pairs with the VTubeStudio app on iPhone. This is generally the best app on iPhone for long term performance/price and has other benefits, such as the on screen buttons to trigger expressions and animations.
Note: You must enable third party connections on the first settings page of VTubeStudio.

### NVidia Tracking

Note : Must have VTubeStudio NVidia Webcam DLC as well. (It's free!) 

This tracking method works with Webcams. It is less accurate than iPhone tracking but is desktop-only. 


On the lower right of VBridger you'll find options for where to send your VBridger outputs. This currently includes Vtube Studio as well as VMC protocol. 
VMC protocol can be sent to any app that uses Virtual Motion Capture, and as long as the names of your outputs match blendshape clips on the VRM or bone names, you'll be able to use VBridger to control your model. 

This includes Vnyan, Warudo, OBSKUR, Vseeface, and more. If your app supports VMC, VBridger can send data to it.

![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/6a43cdbf-f5ec-4903-8e56-b1efb26f75c4)
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/82905d45-59fc-40ce-b96a-0e6ad5317cd6)



## E. Modifiers

The modifiers happen in the order in which they are listed. For example, if you have both smoothing and steps enabled, the smoothing happens before the step effect takes place. 

### Delay
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/132526451/467f1424-3260-483e-be67-1d22cee28855)

Delay is fairly simple, it delays the output by a set value (in ms). For example, a delay of 1000 would delay the output value by one second. 
### Smoothing
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/132526451/c96dfff5-319d-4a15-aaff-cbf287444d93)

Smoothing helps to reduce jitter
### Steps
![image](https://github.com/PiPuProductions/VBridger-Documentation/assets/7431698/7fe026cc-b40d-48e0-8f4b-2ff625c65c9a)

Steps lock a parameter to a specific value, at a specific trigger for a minimum hold time.

The Trigger is the value of the parameter at which the step triggers.\
The Target is the outputted value that the parameter becomes when triggered.\
The Hold Time is a minimum period of time that the parameter will stay after being triggered.\
The Threshold is a offset from the Trigger that it will drop back down

It is important to know that unless specified otherwise, the minimum and maximum of the parameters range have implied steps at their respective values.\
**In the example above, assume the parameter has a range of 0 to 1.**\
The Trigger of the first Step above is 0.3. When the parameter value is below 0.3, the outputted value remains at 0.\
Once the parameter rises to 0.3, the output becomes the Target value, in this case 0.4.\
It has no minimum hold time so it can immediately rise or fall as the parameter changes.
The Threshold for the first Step is 0.1, therefore if the parameter were to fall below 0.3 by 0.1, it would move back down to the next step, 0 in this case.\
If instead it were to rise to the Trigger of the next Step, 0.6, the output value instead becomes, the second Step's Target, 1.\
The second Step has a hold Time of 100 ms and cannot change during this period of time.\
In this example, the second Step hits the maximum value of the range, 1, so cannot go any further up.
But it may move down after it's Threshold is hit, once the hold time is passed.