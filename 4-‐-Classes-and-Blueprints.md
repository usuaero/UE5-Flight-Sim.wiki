# A. C++ Parent Class

* The parent C++ class is where we will eventually add our physics engine code. However, for now we will simply create a blank class where the code can later be incorporated.

* Click the Tools tab at the top of the screen and select ‘New C++ class’.

![Screenshot 2023-11-01 at 1 58 39 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/dc538588-da33-41be-a583-5f24cdeec1f4)

* Select a ‘Pawn’ type and hit next.

![Screenshot 2023-11-01 at 1 59 05 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/9e8fb6a4-4e21-4800-9eb4-10b5b146587d)

* Name your class and create class. In this example, we'll call it 'Aircraft'.

![Screenshot 2023-11-01 at 1 59 50 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/168fc3c2-a2a4-4b9e-8a89-e3199679548e)

* This will start to add the new class’s code into the sim.

![Screenshot 2023-11-01 at 2 00 21 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/85476e0e-b90e-4408-981e-da176cf2ad8a)

* Visual Studio or Xcode may open your class’s C++ and header file.

![Screenshot 2023-11-01 at 2 01 04 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/97c64492-8df5-48cd-b1ed-8496c5e32c35)

* After Unreal is finished adding the code, a message box may appear in Visual Studio saying the project has been modified. Hit the ‘Reload all’ option.

* Then close your sim/engine if it is open, and select the green play button at the top of Visual Studio Start Debugger.

![Screenshot 2023-11-01 at 2 01 59 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/83398369-e46a-48d8-9de0-43b0b8642317)

* This will compile your project with your new class and link the sim to it. This can take some time to finish.
* Once finished, the sim/engine will most likely restart and open itself automatically.
* You now have your parent class created.
* To verify your parent class has been successfully created, select ‘New Empty Blueprint Class’ in the blueprint menu and search “All Classes” for the name of your parent class you created.

![Screenshot 2023-11-01 at 2 02 50 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/20b70ea3-2178-431c-8b16-9e5510f71750)


------------------------
# B. C++ Child Class

* We will now create our child Vehicle blueprint.

* Select ‘New Empty Blueprint Class’ in the blueprint menu, and search “All Classes” for the name of your parent class you created and select.

![Screenshot 2023-11-01 at 2 03 56 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/a3005e3f-79c9-47e2-8512-47283a68d73b)

* Name your vehicle class and create.
* We now have our vehicle class which is operating under our Aircraft (physics) parent class.

![Screenshot 2023-11-01 at 2 04 34 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/f30ca183-45c4-4e22-86a7-9694c69dca77)

* We can now add this vehicle blueprint to our level by going to our level and opening the Content Browser with Ctrl + Spacebar. Navigate to the Blueprints folder and drag your created blueprint into the level. You'll now see your blueprint asset listed in the left-hand window

![Screenshot (17)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/475b76b7-a6e3-4650-8c94-502ad9d57595)

![Screenshot (18)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/cafb3d50-a8fa-45c8-974b-9f245783a6c1)

* You can adjust your blueprint vehicle location using the Transform values on the details window when you select your blueprint to adjust where your model starts (this is temporary as we will define our initial location as an input in our code).
* Now create a vehicle model and camera view in your vehicle blueprint before proceeding with the following sections (Complete the 5- 3D Models section now).

------------------------
# C. Model Possession

* After creating a vehicle model and camera view in our blueprint (see 5- 3D Models section), we must tell the sim that this is our vehicle we want to control.

* To do that, navigate to the blueprints tab at the top -left and select ‘Open Level Blueprint’.

![Screenshot 2023-11-01 at 2 08 25 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/de06042c-ecd4-467f-8883-e11e96686e8d)

* This is the blueprint our level uses to operate. First right click and search for ‘Get Player Controller’.

![Screenshot 2023-11-01 at 2 08 55 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/f8278dee-b6d0-4005-9577-a805fbe65b3c)

* Then, drag off of the ‘Return Value’ point on the ‘Get Player Controller’ node. This will open the node search bar like before, but by opening it by dragging off the node, the box only shows options that make sense for this context. We will search for ‘Possess’ and select.

![Screenshot 2023-11-01 at 2 09 33 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/9814278f-faca-45d2-b0aa-9079a6ce2ef6)

* We’ll now go back to our level and make sure we select our vehicle. Then we can go back to the level blueprint and right click.

![Screenshot 2023-11-01 at 2 10 02 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/004d4833-2ecb-4eb2-86fa-86c97161e297)

* There is now an option to create a reference to our vehicle. Select that node.

![Screenshot 2023-11-01 at 2 10 27 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/d0e46847-b5e5-4a70-9b95-c8e1dadc7ad5)

* Now connect this to the ‘In Pawn’ port on the ‘Possess’ node. Now connect the ‘Begin Play’ event flow to the ‘Possess’ node. We now have a blueprint to tell the level to possess our vehicle for control. The finished blueprint is displayed below.

![Screenshot 2023-11-01 at 2 10 58 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/7b3a03dc-4d75-48eb-b65c-1d74c01c3a81)

* Remember to always Compile your blueprints after making changes. If the Compile button is yellow, recompile to make it green. Saving the blueprint is also a good idea but not required to observe the changes when the sim is ran.

![Screenshot 2023-11-01 at 2 11 43 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/c808a4c2-cb39-46b6-a825-2e4450c6a5f8)

* Now when we run our sim, we should possess the model with our view defaulting to the camera view we set up in our vehicle blueprint.

![Screenshot 2023-11-01 at 2 12 09 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/6b7e2967-57b5-4499-8719-574476bf0736)

------------------------
# D. Calling C++ Functions

We now have a parent and child blueprint class. The child vehicle blueprint can call the functions inside the parent class. To create a function that can be called in blueprints, first open your project’s parent class .cpp and .h file in VS studio or Xcode.

We first need to declare our function in our header file (.h). I’ve created an example function called, ‘Ex_function’. Make sure to add both lines 22 and 23 in your code under the ‘Protected’ category. The ‘Category’ designation on line 22 is the category Unreal will organize your function under in Blueprints, more on that later. Next, define your function, with your parameters defined as the example does.
Here, x0, y0, and z0 are the inputs, and x1, y1, and z1 are the outputs for the example function, and the & symbol is the address operator in C++.

```
UFUNCTION(BlueprintCallable, Category = "FlightSim")
void Ex_function(double& x1, double& y1, double& z1, float x0, float y0, float z0);
```
* Notice that we have defined a category called "FlightSim". This will be useful within our UE project for finding this function.

![Screenshot 2023-11-01 at 2 14 51 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/20e4e41d-9fb8-4bff-a191-62279d99bab1)

* Now open your C++ file (.cpp), and add your function and arguments. In this example, we will change the x, y, and z values by adding 20 to each every time the function is called.

```
void AAircraft::Ex_function(double& x1, double& y1, double& z1, float x0, float y0, float z0)
{
    x1 = x0 + 20;
    y1 = y0 + 20;
    z1 = z0 + 20;
}
```

![Screenshot 2023-11-01 at 2 15 37 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/5d9b8d31-8ec1-4827-8217-9fb3899cb489)

* After writing out our function, make sure to close your sim, if open, and save your C++ and header file. Then rebuild your project. This should take a decent while to finish, if the rebuild finishes within a few seconds, it did not rebuild correctly, so just rebuild again.

In Visual Studio, rebuild by right clicking the name of your sim on the right-hand window and select ‘Rebuild’. The terminal window at the bottom will show the message shown when complete.

![Screenshot 2023-11-01 at 2 18 07 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/3e62226e-1925-45e8-886a-747c334771db)

![Screenshot 2023-11-01 at 2 18 24 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/31ad780b-5fa2-4242-a8df-386eeedc01df)

![Screenshot 2023-11-01 at 2 18 38 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/8a9f9f74-ed82-4546-a976-8350eac4bf00)

* In Xcode, rebuild by selecting Product -> Build.

![Screenshot 2023-11-02 at 11 40 52 AM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/cdab25bf-ed11-4475-b1fe-8752fcc9f9ad)

* Once the rebuild is complete, you can open your Unreal sim and open your vehicle blueprint. You can do this by right-clicking on your vehicle pawn (F-16) on the right-hand side of the main screen, and selecting "Edit".

![Screenshot 2023-11-03 at 10 00 17 AM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/0b21b672-0df2-4442-bd5e-b9d81ebf89bf)

* Right click on the blueprint background and either search for your function name or the ‘Flight sim’ category that we defined in the C++ code.

![Screenshot 2023-11-01 at 2 19 52 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/dbcbe905-cdba-49dd-9660-56a743263c0e)

* Select your function and it will create a node with your specified inputs and outputs. We can test our function by connecting some ‘Print String’ nodes to our outputs.

![Screenshot 2023-11-01 at 2 20 21 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/b7b2b5c6-f071-4a17-8358-95f3239ad670)

* Since our outputs are floats and not strings, when we try to connect the outputs to the print node it will automatically add a converting node. Connect the flow lines to the ‘Begin Play’ event node. The finished blueprint is shown below. We can test our function by specifying different inputs on the node itself as shown.

![Screenshot 2023-11-01 at 2 20 57 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/5bafe854-4777-4e82-9fec-ab2da9d84c01)

* We can modify how our strings are printed by expanding the print node, where we can change the color and duration.

![Screenshot 2023-11-01 at 2 21 33 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/f83fd3c4-9563-4029-a812-2e496565ccfa)

* Remember to compile your blueprint, then run your sim. You’ll see your printed outputs at the top left of the screen.

* Remember you must rebuild your Visual Studio or Xcode project every time you alter your C++ or header file.

* Running your project should now look something like this:

![Screenshot 2023-11-01 at 2 22 41 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/bff932bf-6ba3-4987-94e7-6980d9bca46c)


------------------------
# E. Example Tick Function

Let’s create a function that moves the vehicle forward incrementally by some distance every time tick. Unreal Engine defaults to centimeters for its units. We will create a function that is called every time tick and modifies the location of the vehicle.

Let’s open our c++ file to implement our function. We will create a function that is called ‘move_forward’ with the input ‘A’, which will be our amplitude, along with the input ‘loc’ which is the current location of our vehicle. The function will have the output ‘delta’ which is our changed location. The function is shown below along with the associated header file.

Header file code:
```
    UFUNCTION(BlueprintCallable, Category = "FlightSim")
    void move_forward(float& delta, float loc, float A);
```

CPP code:
```
void AAircraft::move_forward(float& delta, float loc, float A)
{
    delta = A + loc;
}
```

![Screenshot 2023-11-01 at 2 24 36 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/3b142e5a-439a-45fd-b8ee-1abbf7f721f0)

Rebuild the project and open the vehicle blueprint. We will insert our function node along with the ‘Get Actor Location’ and ‘Set Actor Location’ nodes. These nodes utilize vector variable types, therefore, to modify a single value of the vector, we must break it up. So, search for the ‘Break Vector 3f’ node and connect to the ‘Get Actor Location’ node.

Connect the vector element you want to modify to your function; this depends on how your vehicle is oriented. In my coordinate system in the sim, y is the forward direction and will be the one I will modify.

After modifying the vector element, we must combine it back into the vector. So, search for ‘Make Vector’. Combine the elements together and connect to the ‘Set Actor Location’ node. We will define our amplitude A on the function node itself and connect the blueprint as shown.

![Screenshot 2023-11-01 at 2 25 38 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/75b3040d-29c8-4f1e-8367-6f05a8239b00)

We will compile the blueprint and run the sim. Seeing that our vehicle moves increasingly by A with every time step.

![Screenshot 2023-11-01 at 2 26 02 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/59a2e5d7-4282-4c7d-9818-e38aa1b6022f)




