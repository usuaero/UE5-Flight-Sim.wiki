# A. Importing STL Models

* First, we find an F-16 model from Thingiverse.com and download.

* Go to https://www.thingiverse.com/thing:4909278 and click on 'Download all files'.

![Screenshot 2023-11-01 at 2 30 21 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/07551920-5e76-48b2-a027-68582576c72c)

* Extract the downloaded folder to access the STL file

* In order to use an STLModels need to be converted to a .glb file type. Some programs that can convert 3D models to the .glb file type include:
> * Paint 3D
> * Microsoft Paint 3D
> * Microsoft Remix 3D
> * Blender
> * Trimble 3D Warehouse
> * SketchUp
There are also many website that can be used to perform the conversion. For example, https://fabconvert.com/convert/stl/to/glb

* We will convert an F-16 STL to GLB using Paint 3D as an example.

* Open the model in Paint3D

![Screenshot 2023-11-01 at 2 31 03 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/d714e5ff-8d80-45f4-ad4c-17e8e0755152)

* Then, save the model. ‘Menu’ -> ‘Save as’ -> ‘3D Model’

![Screenshot 2023-11-01 at 2 31 43 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/a7ac3e0c-d032-4376-b77a-36e171dc0cb2)

* Then, select to save as a .glb file type.

![Screenshot 2023-11-01 at 2 32 09 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/d00571fb-51f7-4b69-82a1-fee2289f33c3)

* Once the file is in .glb format, it can be added to the Unreal Engine project.

* Open the Content Browser by pushing 'CTRL + Spacebar'

* Navigate to the All -> Content -> Blueprints Folder

* Drag the .glb file into this folder. 

![Screenshot 2023-11-01 at 2 44 22 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/81d7eaee-2066-412a-861a-939b8c70b484)

* Once it appears in that folder, open your vehicle blueprint and click on the Viewport tab towards the top. Then, drag the model into the blueprint viewport window. You should now see the model.

![Screenshot 2023-11-01 at 2 46 15 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/22b746d3-172a-4da6-9226-e5e77b505320)

------------------------
# B. Scaling, Rotating, and Origin

* It's likely your vehicle was imported at the wrong size and orientation with a wrong origin.
* First, let's look at the model's scale and orientation.

## Scale and Orientation
* We can change aspects of the model such as scale, rotation, and location from the details menu on the right side after clicking on the model.
* We will implement the traditional aircraft coordinate system with a reversed z axis. This results in a positive X-axis out the nose of the aircraft, positive Y-axis out the right wing, and positive Z-axis pointing upwards.
* This specific F-16 model needs to be scaled and rotated to be oriented with the coordinate system in the lower-left corner of the screen. This model is giant and needs to be scaled to something more reasonable, around 5%. The model also needs to be rotated 90 deg in the x(roll) axis, and -90 deg in the z(yaw) axis. 

![Screenshot (14)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/8f3fe5e9-dc07-49a7-9cf5-1663c8d2dc69)

## Origin Location
* Unfortunately, Unreal Engine doesn't have an easy built in way to choose the origin of your model, however, there is a work around. We will need to import a Scene object by searching for 'Scene' in the Add tab on the left side.

![Screenshot (7)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/92652744-6eb2-478d-800b-47fee1aa7afa)

* Next, drag your model asset into the Scene object. This will make the model a component of the Scene as shown by the now present dropdown arrow to the left of the Scene object.

![Screenshot (8)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/2e84a5e2-9908-4206-917d-1439057e286e)

* We can now adjust our model's origin by clicking on the model and changing the Transform Location on the left window. Adjust this origin to the CG of the aircraft. For demonstration sake for this model, a change of -550 in the X direction and -100 in the Z direction will get us in the ballpark. Make sure you are changing the location of the model and not the Scene asset.

![Screenshot (15)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/1e9303e1-ec3e-4939-b2b0-80686c4166c7)

* Now, when you select the Scene asset, the origin should show around the CG.

![Screenshot (13)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/2b91b94a-ee7f-4ba5-94f5-1f19c62f81df)

------------------------
# C. Model Appearance

* We can change the appearance of the model by using a material.
* To create a material. Open the content browser with CTRL + Space bar.
* Right click in the window and select ‘Material’ under ‘Create Basic Asset’, then rename.

![Screenshot 2023-11-01 at 2 47 30 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/b15bce7f-666e-47c3-9d73-af5d288d6ace)

* Navigate to the ‘Materials’ section in our model detail window and select our new material from the drop-down menu.

![Screenshot 2023-11-01 at 2 48 02 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/1a2bb812-d7ca-42ef-a1e1-9b47d1b1185c)

* Our model now has the appearance of our new material. To edit our material, open the material by opening the Content browser again and double clicking on the material.

* This will open a new window for the material. Right click in the grid and search ‘Constant3Vector’ then select.

![Screenshot 2023-11-01 at 2 48 34 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/c69deee9-e269-40c5-97ce-a0414d10d012)

![Screenshot 2023-11-01 at 2 48 55 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/320a5b07-d883-4de3-bcc6-2a3ced5ee48b)

* Right click the added node and select ‘Convert to Parameter’. Then connect the node to the skin.

![Screenshot 2023-11-01 at 2 49 21 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/772ac387-be9f-49c9-aa35-1e90495ec75e)

![Screenshot 2023-11-01 at 2 49 38 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/56d28e05-cab8-43ca-b09e-b7f7f5e5884c)

* You can change the color by double clicking the big square in the node and selecting a color and clicking OK.

![Screenshot 2023-11-01 at 2 50 03 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/e1a57d6d-458c-4864-9261-a55e4523a39b)

* Press CTRL + S to save the skin. Our model’s color has now been changed.

![Screenshot 2023-11-01 at 2 50 29 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/f112a394-b988-43b9-aa72-4508d790e08f)

Click the Compile button in the top left corner in the blueprint if it is yellow to turn it green.


------------------------
# D. Setting a Camera
* Next, we will setup your camera view for your vehicle. Open your vehicle blueprint, and navigate to the 'Viewport' tab 

![Screenshot (745)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/c8026f67-a881-44d8-b3f7-12a2ec9b8f45)

* Click on the Add button and add both a 'Spring Arm', then 'Camera'.

![Screenshot (746)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/7e04e155-bd5f-40a5-be07-2ab6f9b84594)
![Screenshot (747)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/f3144cef-70de-4c67-b948-7fd175224a24)

* The camera asset needs to be a component of the spring arm, drag the camera onto the spring arm to do this. The spring arm should have a dropdown arrow to its left if done correctly.

![Screenshot (748)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/e682eb23-643c-4bb8-b71f-fedb6309b280)

* Next, click on your camera asset, this should display the origin of the camera in the viewport to show where the camera is. 

![Screenshot (749)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/6b2fa3af-8a0f-4a01-92d7-032088fa1363)

* Use the transformations in the right-hand window to orient the camera for the desired view.

![Screenshot (750)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/cb6923a1-b928-40b3-9fe5-c00bd1aaa025)

* Save and compile your blueprint. Now when the level possesses the model when the simulation is ran (complete Model Possession section), the view will default to our camera view.

![Screenshot (751)](https://github.com/usuaero/UE5-Flight-Sim/assets/130498164/30ea4ce0-3617-4c99-9773-7961b5f170d8)


