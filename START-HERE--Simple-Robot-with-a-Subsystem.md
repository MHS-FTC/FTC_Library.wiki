Lets suppose I have a simple robot, that has a single servo that controls a dial on a dashboard that goes from red to green.

We want to have the ability to add extra features to this robot and make is really simple to make changes to the basis of the control so it is changed on all our programs. This is all made possible by this library. 

## Step 1
Download the latest stable release of this repository and put the extracted folder (currently named "FTC_API", but it might be different) into the teamcode folder on Android Studio. 

If you open one of the classes, you should see a statement like ```package org.firstinspires.ftc.teamcode.FTC_API.Autonomous;```. This should match the folder path it is in. //TODO: Add more here

## Step 2
It is recommended to set your teamcode folder up with a couple of additional folders:
* Autonomous
    * Modules
* Teleop
* Robot
    * Subsystems
* (in addition to the API_FTC folder you just added)