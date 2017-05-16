# Welcome to the Make-A-Pede Arduino Library wiki!

## Installation
Download all three files in [this](https://github.com/Automata-Development/Make-A-Pede/tree/master/3.0/MakeAPede) directory and place them in a folder named "Make-A-Pede". Open Make-A-Pede.ino in the Arduino IDE and upload the sketch to the robot.

**The "Intel Curie Boards" package *must* be installed using the Boards Manager (Tools->Board->Boards Manager) and "Arduino/Genuino 101" must be selected in the Tools->Board menu.**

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
### ```usSetup(int trigPin, int echoPin)```
Setup the ultrasonic sensor with the given trigger and echo pins.
### ```usReadDistance()```
Read distance from ultrasonic sensor in inches.
### ```usReadDistance(int unit)```
Read distance from ultrasonic sensor in the specified units (```CM``` or ```IN```).
### ```enableObstacleAvoid(bool enable)```
Enable/disable the obstacle avoid program using the ultrasonic sensor. If enabled, robot will stop driving forwards 10 inches before hitting objects.

