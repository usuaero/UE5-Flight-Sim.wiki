# A. Inputs Setup
This section will cover how to setup inputs to create events inside blueprints. For now, we will setup the Aileron, Elevator, Rudder, and Throttle inputs, where others will be added later.

* Open your Project Settings and go to the Inputs section.

![Screenshot (21)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/c840db09-b48c-4135-b627-5a3e6721d5f7)
![Screenshot (22)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/76f8e5af-fe5c-473a-b866-00a6c0e515df)

* There are two types of inputs defined here, Action and Axis. Action inputs are inputs that are a single action, used for applications like toggling controls, changing camera views, etc. Where Axis inputs that could have a range of values, such as the value from a flight stick. For this example we will implement Axis Inputs.

* Add an input by clicking the plus symbol next to Axis Mappings and name this as Aileron.

* Now that we have an input we need to designate what keys/device input correspond to that input inside the sim. Click the plus symbol next to Aileron and designate the key by either finding the key in the drop down menu or by selecting the keyboard button next to the box and pressing the desired key. For this example, we will add a 'A' and 'D' keys as our inputs as changing the scale to create opposite directions. 

![Screenshot (23)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/c610b3c4-c5c3-4b05-9fdd-b83f37cb6e1a)

* We will repeat this same procedure for the Elevator, Rudder, and Throttle as shown. The scale value can be changed to adjust the scale and direction of the input.

![Screenshot (29)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/e75b436d-7113-4d52-8fd7-1d1be41a50b0)

* We can now go to our vehicle blueprint, where we can now search and add our new event input nodes.

![Screenshot (25)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/44e07234-87c4-4c3b-b3bf-c7bfaa2c49f2)
![Screenshot (26)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/db16f654-21b7-4c3c-8544-ef6d05bebcab)

------------------------
# B. Controller Setup


------------------------
# C. Example: Rotating with Inputs

* After setting up our input event nodes in a previous section, we can create a blueprint to use these inputs to change the rotation of our vehicle. This blueprint is very similar to the moving forward example where here we utilize 'Get/Set Actor Rotation' rather than 'Get/Set Actor Location'. 

![Screenshot (28)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/22e34922-ad36-4d12-96d4-675589cb16a9)

* We can compile and run our sim. By pressing the respective input keys the vehicle should rotate, however, probably not in the way we'd expect an aircraft to rotate. This blueprint is only rotating the vehicle around the axes and not updating the aircraft states and respective axes. The speed and direction of the rotation can be altered in the blueprint or in the Inputs settings.

Tip:
* You can organize your blueprints by adding comment boxes as seen in the above image. To do this, highlight the nodes you want and press 'c'.