# Prerequisites
## For Windows:

## For Mac: 
* Make sure you are using a modern OS system. The steps below were performed using Sonoma 14.0 on a 2019 16-inch MacBook Pro with 32 GB memory.
* Update to the most current version of Xcode using the App Store. The steps below were performed using Xcode 15.0.1.

------------------------
# Unreal Engine
* Go to https://www.unrealengine.com/en-US/
* Go to the ‘Products’ tab and select ‘Unreal Engine 5’

![Screenshot 2023-10-31 at 3 35 29 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/c95386aa-f464-461e-bcc7-6985f4c3ca7f)

* Scroll down and select ‘Download now.’

![Screenshot 2023-10-31 at 3 36 09 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/69153fed-54da-44d3-97da-355bd7373450)

* Select ‘Download launcher’

![Screenshot 2023-10-31 at 3 36 35 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/8df03e42-6fd5-4fc8-9bee-df227232477f)

* Make an Epic Games account or login with another method

![Screenshot 2023-10-31 at 3 37 09 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/defabff4-7bb7-4a6b-9c35-5ad99a7e81cc)

* Once logged in, click the ‘Unreal Engine’ tab on the left side

![Screenshot 2023-10-31 at 3 37 40 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/ea703e77-9189-4cc2-a607-f51a78571370)

* Click the ‘Library’ tab at the top

![Screenshot 2023-10-31 at 3 38 45 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/1f817643-3666-4ad7-bc6d-29d3d2ddb6f9)

* Click the yellow plus next to ‘Engine Versions’ and select version which version you would like to install. (Windows users can install 5.1. Mac users should install version 5.3 or later to make it more compatible with Xcode.)

![Screenshot 2023-10-31 at 3 39 29 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/d980cb80-42ef-466b-99f7-d6f07f3725a5)

* Choose a location and install (larger install)
* May pop up with other resources to install (prerequisites), accept to proceed with installation.
* You have now successfully installed Unreal Engine and will be able to launch Unreal Engine from the Epic Games launcher to create projects.

![Screenshot 2023-10-31 at 3 46 54 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/37d6b2c9-d0f0-4978-b744-68b00c2237c8)

---------------------------------------
# Cesium Plugin

* In the Epic Games Launcher, go to the ‘Unreal Engine’ tab on the left side, then ‘Marketplace’ at the top.
* Search for Cesium in the marketplace

![Screenshot 2023-10-31 at 3 48 48 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/c6519f2b-c1b6-49d1-b917-a71d60199cbf)

* Select ‘Cesium for Unreal’, then ‘Install to Engine.’

![Screenshot 2023-10-31 at 3 49 20 PM](https://github.com/usuaero/UE5-Flight-Sim/assets/7909175/37a15da4-f172-411b-b67b-e075b3ab945e)

* Select the version of Unreal Engine that you’d like to install Cesium to (Should be 5.3 or later for Mac users).
* You have now successfully installed the Cesium plugin.

# Visual Studio


chLine using [gfortran](https://gcc.gnu.org/fortran/) on Linux. No other compilers have been tested.
* OpenMP (usually comes with gfortran) and make.
* We recommend ParaView for data visualization. It can be downloaded [here](https://www.paraview.org).

# Installation

## Linux
On Linux systems, open the terminal and navigate to the MachLine directory. Simply execute

```
make
```

## Windows
On Windows systems, Machline requires the [installation of certain compiler suites](Windows-Fortran-Compiler-Installation). Once the compiler suites are installed, open the terminal and navigate to the Machline directory. Simply execute

```
make
```


## Mac
MachLine has not yet been tested on Mac systems. Please try it out and let us know what (if any) issues you have.

# Testing the Installation
For unit tests, we use pytest. Information on installing Python and the pytest module may be found [here](https://docs.pytest.org/en/6.2.x/). Once pytest is installed, unit tests are run from the main MachLine directory simply by executing

```
py.test test/
```
on Linux. The command is somewhat different on other operating systems. Please read the pytest documentation for more information.

# Make Options
The Makefile has several compilation options:

| Option |   |
| ------ | - |
| ```default``` | Standard parallel compilation. |
| ```debug``` | Parallel compilation with some helpful flags added for debugging. Should be used by developers. |
| ```wall``` | ```debug``` on steroids. Makes the compiler tell you everything you've even thought about doing wrong. Very helpful for cleaning up unused variables. Not recommended for everyday developing. |
| ```serial``` | Standard compilation in serial (i.e. doesn't include the OpenMP flag). |
| ```debug-serial``` | Same as ```debug``` but without the OpenMP flag. |
| ```clean``` | Removes all compiled files. |