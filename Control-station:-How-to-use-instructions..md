# Control station
Now that the Raspberry pi is fully configured we can start using it. 

The control station works as a "controller" and hotspot. Through the dashboard you can choose which base station the robot should listen to. The control station also creates its own WiFi hotspot to which all base stations and the robot automatically connect. By working like this you are not dependent on the local network and this system can therefore be used everywhere.

## Instructions
## Step 1: Connect to Rpi wifi
First we need to connect to the raspberry pi wifi hotspot.
Search for available WiFi networks and connect to the Raspberry Pi (default SSID: Rpi-WiFi, password: 123456789)

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/wifi1.png">

## Step 2: Go to the dashboard
When you are connected, open an internet browser and go to: `http://192.168.0.1:1880/ui` or click http://192.168.0.1:1880/ui

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/nodedash.png">

This was it, now you can choose which base station the robot is listening to and you can see the last command executed by the robot.
