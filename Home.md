# Welcome to the Make-A-Pede Arduino Library wiki!

## Installation
Download all three files in [this](https://github.com/Automata-Development/Make-A-Pede/tree/master/) directory and place them in a folder named "MakeAPede". Open MakeAPede.ino in the Arduino IDE and upload the sketch to the robot.

**The "Intel Curie Boards" package must be installed using the Boards Manager (Tools->Board->Boards Manager) and "Arduino/Genuino 101" must be selected in the Tools->Board menu.**

## Functions
### ```setupMaP()```
Configures Bluetooth and outputs for Make-A-Pede. Should be called in ```setup()```.
### ```bluetoothControl()```
Receives and processes messages from connected Bluetooth device. Should be called in ```loop()```. Calls ```userCode()``` repeatedly.
### ```setLeftSpeed(int speed)```
Set the speed of the left side of the drive in the range of 0-255. 
### ```setRightSpeed(int speed)```
Set the speed of the right side of the drive in the range of 0-255.
### ```setLeftDirection(int dir)```
Set the direction of the left side of the drive (```LOW``` (forwards) or ```HIGH``` (backwards)).
### ```setRightDirection(int dir)```
Set the direction of the right side of the drive (```LOW``` (forwards) or ```HIGH``` (backwards)).

