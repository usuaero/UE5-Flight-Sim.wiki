# A. Starting a New Project

* Launch UE (Unreal Engine) from the ‘Library’ tab in the Epic Games Launcher
* Select: Games-> Blank-> C++
* Name project and save to a location.
* Then click Create.

![Screenshot 2023-10-31 at 3 56 10 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/decfaf2b-d243-4586-b643-ae27d3881946)

* This will create a new Unreal Engine project.

## Windows/Visual Studio Users:
> * This will take some time to create. Be patient. If after a couple minutes the project screen freezes or gives an error message, open it in Visual Studio by the link on the error message or using the file in the project’s file explorer (covered more in “File Navigation” section)

![Screenshot 2023-10-31 at 3 57 41 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/7a6e239c-5034-4f1c-975d-0ad2c9247f4b)

![Screenshot 2023-10-31 at 3 58 03 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/1a7938b2-8984-45dd-a0f5-8c8d86c6d488)

> * Now find your project name on the right-side window, right click, and select ‘Rebuild.’

![Screenshot 2023-10-31 at 3 58 39 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/728044ea-6bb1-4fe4-82dd-767f53be2144)

> * This will rebuild your new project and fix the corrupted files. This can take some time to finish.

![Screenshot 2023-10-31 at 3 59 20 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/b9cd71f9-ba61-4e38-aa1d-023e67ee17eb)

> * Once it’s finished you can open your project either from the Epic Games Launcher or by opening the Unreal Engine application from in the project file.

![Screenshot 2023-10-31 at 4 00 11 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/9bf8ff57-d14c-4ddd-9a3f-fe5f297b9bff)

![Screenshot 2023-10-31 at 4 00 48 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/4e421b73-4e8d-47a2-8fab-473a14ddbb6a)

## Mac/Xcode Users:
> * Xcode should automatically start and set up the project files. This should take awhile, perhaps 10-20 minutes. You can see what Xcode is working on in the top right-hand corner of the center screen.

![Screenshot 2023-11-04 at 9 23 00 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/b21e84c9-0a55-4047-ad9b-b791454a87f1)

> * Once Xcode says "Ready" you can build the project by selecting Product -> Build.

![Screenshot 2023-11-04 at 9 45 45 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/38b3756f-2f11-4422-99d1-462b1c25f609)

> * Once this is complete, Xcode should be linked to your project successfully. You can now close Xcode and the UE project. You will need to open and edit both of these in the future.
> * You can open the UE project by double-clicking the .uproject file in the project folder.
> * You can open the Xcode project by double-clicking the (Mac).xcworkspace file in the project folder. 

## All Users:

* The first time your project opens it will have to compile shaders. This can take some time. Luckily, it only needs to do this once and subsequent openings will be much quicker.

![Screenshot 2023-10-31 at 4 01 28 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/58424ef3-41bb-492a-aff6-cc4d1b0c31f6)

* Depending on your computer’s graphics, you may be prompted to upgrade your graphic drivers during startup. You can upgrade if desired, otherwise, most of time it’s fine to select ‘No’.

![Screenshot 2023-10-31 at 4 02 05 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/0e95d3e1-7e69-499c-9cab-f21db5c3746f)

------------------------
# B. Menu Overview

* The left-hand side menu is where you can add assets to your project such as actors and pawns.

![Screenshot 2023-11-01 at 1 37 56 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/6a8f6757-2423-4d05-a26a-20505e9972b6)

* The right-hand side menu is where you’ll find all your items that are apart of your sim. Clicking on an asset will bring up a details menu below.

![Screenshot 2023-11-01 at 1 38 28 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/10cd41e6-88dc-431b-a740-cec9a99a2371)

* At the top is the blueprint menu where you can open or edit blueprints or change your Gamemode Blueprint

![Screenshot 2023-11-01 at 1 39 22 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/eaba9cf8-1e2e-44ec-b17e-5d18cfdba42f)

* Pressing CTRL and spacebar simmultaneously will bring up the Content Browser at the bottom of the screen. This gives you access to all your simulator files for easy access and adding by dragging assets in.

![Screenshot 2023-11-01 at 1 41 11 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/0ea27611-d0b8-40f0-b94e-820cf7629991)

* The ‘Settings’ tab on the upper right side is where you’ll find the world and project settings.

![Screenshot 2023-11-01 at 1 41 52 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/1232c06f-8374-47b7-8545-4226dc9a9820)

Project Settings contains many setting options including ‘Input’. Input is where you define inputs from a device to use as your sim controls.

![Screenshot 2023-11-01 at 1 42 28 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/2ee9a5e8-f58b-4f62-8b42-dafb53cf9cff)

------------------------
# C. Basic Controls Overview

* You can interact with your sim by clicking on the display screen and using these button inputs:
> * Left-click: Select object
> * Hold Right-click: Pan
> * Hold Right-click + (W,A,S, or D) to move around
> * Hold Middle Mouse Button for small movements
> * You can adjust your travel speed with the camera speed at the top right of the screen.

![Screenshot 2023-11-01 at 1 43 31 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/6f4025a9-dc56-4680-a34e-cb9f61253ca5)

------------------------
# D. File Navigation

* You have access to all your files in the file explorer. The image shown should look similar to your project, but not identical as there are additional files present in the example.

* Double clicking on the blue, Unreal Engine Project will launch your project.

![Screenshot 2023-11-01 at 1 44 26 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/18381929-0acb-4bae-84fc-a494e8f37374)

* Clicking on the .sln file will open Visual Studio.

* This is where you will be able to change your blueprints and classes in the C++ code. This is how we will implement physics and aerodynamic models, control systems, and aircraft specifications.

* You can see I have my Aircraft class opened. (My sim’s physics model)

![Screenshot 2023-11-01 at 1 45 06 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/6243d0ff-bfb8-46a8-b9b0-c9889820c68f)

* Going back to your file explorer, in your ‘Content’ folder is where you’ll find all your assets. This is essentially your Content Browser in Unreal Engine from before.

![Screenshot 2023-11-01 at 1 45 35 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/b2334b64-29d7-4010-8512-7f4689f90c56)

