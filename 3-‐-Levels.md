# A. Level Creation

* To create a level, navigate to the ‘File’ tab at the top left of the page and select ‘New Level’.

![Screenshot 2023-11-01 at 1 56 28 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/4366e24f-de59-4c16-861a-08b716da89d4)

• You will see different level options which will include certain aspects into your level automatically. Since we plan to implement Cesium, we can start with an ‘Empty Level’.

![Screenshot 2023-10-31 at 4 33 39 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/5850502d-1e13-4853-b741-003a7539eef5)

* We now have an empty level ready for Cesium. You can save/open levels from the previous menu.

![Screenshot 2023-10-31 at 4 34 18 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/7624d54a-b5a0-43ce-8bcd-abd9323bda7e)

------------------------
# B. Default Levels

* Your Unreal project will open an unnamed level by default on startup. We can select a specific level for the editor to open automatically, as well as the start level for the ‘game’.

* Open your ‘Project Settings’, then navigate to the ‘Maps & Modes’ section.

![Screenshot 2023-11-01 at 1 47 42 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/f130d573-4458-4606-8e52-7092ea2cd66b)

* Under ‘Default Maps’, you can then specify which map for the editor to open on startup from the ‘Editor Startup Map’ dropdown menu along with the default game level under ‘Game Default Map’. Make sure to close the menu window when finished as changes in the Project Settings menu are only saved/implemented when the window is closed.

![Screenshot 2023-11-01 at 1 48 09 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/bc5e184c-c3cb-4b5b-b75e-2aae6a36f2e1)

------------------------
# C. Adding the Cesium Plugin

* Open the ‘Settings’ tab at the upper right.

* Click on ‘Plugins’.

![Screenshot 2023-11-01 at 1 49 15 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/258a595c-6e57-471b-a08d-e11a33a9f1d2)

* Search for Cesium, check the checkbox and ‘Restart Now’. Your project will now restart and add the Cesium plugin.

![Screenshot 2023-11-01 at 1 49 45 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/80b3350d-77e3-421b-998c-1e889e42ae6f)

* Once your sim has restarted, click on the now available Cesium tab on the right side and ‘Connect to Cesium ion’. You’ll then be redirected to login. Use the same account used to sign up for Unreal Engine/Epic Games.

![Screenshot 2023-11-01 at 1 50 25 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/5a61a4ed-92dc-4c19-bc9e-bc11cbb07ecf)

* Return to UE and import the desired Cesium Assets. We’ll add the ‘Cesium World Terrain + Bing Maps Aerial Imagery’. You may be prompted to create a new Token. If so, select ‘Create New Project Default Token’.

![Screenshot 2023-11-01 at 1 50 56 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/d97fed47-b0d1-4f29-a693-de126b4efc17)

* You’ll now have a number of Cesium assets in your menu. Select the ‘Georeference’ asset and go to the detail tab below it. Insert any location on earth you’d like. We’ll use the coordinates of Cache Valley:
> * Origin Latitude: 41.780678
> * Origin Longitude: -111.849168
Note that you may not be able to see any terrain imagery in your main view yet.

![Screenshot 2023-11-01 at 1 52 13 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/baf62ac6-31a6-4245-b560-5dcc5a92d003)

* Now go back to the Cesium tab on the left side of the screen and add ‘Cesium SunSky’. You now have a sun and should be able to see the terrain in your main window.

![Screenshot 2023-11-01 at 1 53 32 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/0d5cabf9-8697-489f-a386-5a8ed47afc12)

* You can specify the location-accurate lighting in the details tab on the right side with a time-zone, time of day, and date.

![Screenshot 2023-11-01 at 1 54 02 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/665c07c3-f23b-465e-8b00-7d576ef9f484)

* NOTES: 
    *Depending on the terrain that is loaded, your view may be under the ground. Simply fly above the map using the controls discussed in the Basic Controls Overview section
    * Remember to save your level from the menu or with CTRL + S



