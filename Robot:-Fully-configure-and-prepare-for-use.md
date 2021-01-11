The robot will listen to the received mqtt messages and perform the receive command. The robot is currently simulated via xojo and an arduino nano iot with LEDs.

## Getting Started
## Step 1: Arduino IDE Install
Before starting this installation procedure, make sure you have the latest version of the Arduino IDE installed in your computer. If you don’t, uninstall it and install it again. Otherwise, it may not work.
## Step 2: Install SAMD package
1. Navigate to the Tools menu, then go to Boards, then Boards Manager.
2. Search for Arduino Nano IoT to bring up the SAMD package.
3. Install this package, and you should theoretically be ready to transfer files after selecting the board and your COM port.
## Step 3: install the necessary libraries
To access the library manager in the Arduino IDE and install the mentioned library, you simply need to go to sketch ->Include library – > Manage libraries. On the popup that opens, just search for “PubSubClient” and install the one in the figure below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/pubsubclient.jpg">

## The code
You can download the provisional code for the robot [here](https://github.com/lander-creator/Offscreen-programming/raw/main/mqtt_nano33_ROBOT.zip).
