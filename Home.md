# Welcome to the Make-A-Pede Arduino Library wiki!

## Installation
Download or clone the repository. Open library/MakeAPede/MakeAPede.ino in the Arduino IDE and upload the sketch to the robot.

**The "Intel Curie Boards" package must be installed using the Boards Manager (Tools->Board->Boards Manager) and "Arduino/Genuino 101" must be selected in the Tools->Board menu.**

To use the gyro on the Arduino 101 or to use the eye displays, ``#define USE_IMU`` and/or ``#define USE_DISPLAY`` must be uncommented at the top of MakeAPede.h.

## Functions
### ```void setupMaP()```
Configures Bluetooth and outputs for Make-A-Pede. Should be called in ```setup()```.
### ```void bluetoothControl()```
Receives and processes messages from connected Bluetooth device. Should be called in ```loop()```. Calls ```userCode()``` repeatedly.
### ```void userCode()```
Function defined in user's sketch called in the loop inside ``bluetoothControl()``. **This must be defined inside the user's sketch.**
### ```void setLeftSpeed(int speed)```
Set the speed of the left side of the drive in the range of 0-255. 
### ```void setRightSpeed(int speed)```
Set the speed of the right side of the drive in the range of 0-255.
### ```void setLeftDirection(int dir)```
Set the direction of the left side of the drive (```LOW``` (forwards) or ```HIGH``` (backwards)).
### ```void setRightDirection(int dir)```
Set the direction of the right side of the drive (```LOW``` (forwards) or ```HIGH``` (backwards)).
### ```int getLeftAntennae()```
Get the current value of the left antennae sensor (```LOW``` (not pressed) or ```HIGH``` (pressed)).
### ```int getRightAntennae()```
Get the current value of the right antennae sensor (```LOW``` (not pressed) or ```HIGH``` (pressed)).
### ```void enableObstacleAvoid(bool enable)```
Enable/disable obstacle avoidance using the antennae sensors.
### ```void getHeading()```
Read the value of Arduino 101's integrated gyro into the "heading" variable. **Only available on the 101 and if USE_IMU is defined in MakeAPede.h.**
### ```void setupDisplay()```
Configure eye displays. **Only available if USE_DISPLAYS is defined in MakeAPede.h.**
### ```void showEyes()```
Display eyes on the displays. **Only available if USE_DISPLAYS is defined in MakeAPede.h.**


