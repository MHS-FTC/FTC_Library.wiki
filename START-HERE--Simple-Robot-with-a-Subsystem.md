Lets suppose I have a simple robot, that has a single servo that controls a dial on a dashboard that goes from red to green.

We want to have the ability to add extra features to this robot and make is really simple to make changes to the basis of the control so it is changed on all our programs. This is all made possible by this library. 

## Step 1
Download the latest stable release of this repository and put the extracted folder (currently named "FTC_API", but it might be different) into the teamcode folder on Android Studio. 

If you open one of the classes, you should see a statement like ```package org.firstinspires.ftc.teamcode.FTC_API.Autonomous;```. This should match the folder path it is in. //TODO: Add more here

## Step 2 - Create file structure and 
It is recommended to set your teamcode folder up with a couple of additional folders:
* Autonomous
    * Modules
* Teleop
* Robot
    * Subsystems
* (in addition to the API_FTC folder you just added)

Then, inside the the Robot folder, go ahead and create a file called `SimpleRobot.java`.

Open this file and enter the following code

```java

import org.firstinspires.ftc.teamcode.FTC_API.Robot.RobotBase;

public class SimpleRobot extends RobotBase {
    //Will store subsystems as pubic fields here. 
    //This is bad practice generally, but it makes a lot of sense so we can manipulate them directly
    SimpleRobot() {
     //This is the constructor where we will call "addSubsystem()"
    }
}
```

This is the start of the hardware for the bot. This is intentional, keep control and hardware separate. That way, you can modify the hardware (changing a limit from lets say 0.9 to 0.8) once, and have it change for all of the programs you might be using ("TestTeleop", "Test2Teleop", "CompTeleop", "OnlyArmTelop", etc.).

Let's leave this class alone for now and create the subsystem we will actually be controlling. 

## Step 3 - Create Subsystem
