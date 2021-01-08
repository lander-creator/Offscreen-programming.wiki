Each base station records the displayed cards in sequence. Every time a card is read, a verification LED lights up. The recorded sequence can be repeated indefinitely by pressing the replay button each time. Whenever a recording is played, the replay led will light. If you want to record a new sequence, press the reset button. The reset led will flash as confirmation.

## connection diagram
![](https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/Aansluitschema-basisstationV1.jpg)

## Getting Started
## Step 1:Arduino IDE Install
Before starting this installation procedure, make sure you have the latest version of the Arduino IDE installed in your computer. If you don’t, uninstall it and install it again. Otherwise, it may not work.

Having the latest Arduino IDE software installed from https://arduino.cc/en/Main/Software .

## Step 2:Installing ESP32 Add-on in Arduino IDE
To install the ESP32 board in your Arduino IDE, follow these next instructions:

1. In your Arduino IDE, go to File> Preferences

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp1.png">

2. Enter `https://dl.espressif.com/dl/package_esp32_index.json` into the “Additional Board Manager URLs” field as shown in the figure below. Then, click the “OK” button:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp2.png">

**Note**: if you already have the ESP8266 boards URL, you can separate the URLs with a comma as follows: `https://dl.espressif.com/dl/package_esp32_index.json, http://arduino.esp8266.com/stable/package_esp8266com_index.json`

3. Open the Boards Manager. Go to Tools > Board > Boards Manager…

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/eps3.png">

4. Search for ESP32 and press install button for the “ESP32 by Espressif Systems“:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp4.png">

5. That’s it. It should be installed after a few seconds.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp5.png">

Now that the installation is done we can choose the right board and start programming.

## step3: Board selection
Plug the ESP32 board to your computer. With your Arduino IDE open, follow these steps:

1. Select your Board in Tools > Board menu (in my case it’s the DOIT ESP32 DEVKIT V1)

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp6.png">

2. Select the Port (if you don’t see the COM Port in your Arduino IDE, you need to install the [CP210x USB to UART Bridge VCP Drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers):

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp7.jpg">

## Step 4: install the necessary libraries
To access the library manager in the Arduino IDE and install the mentioned library, you simply need to go to sketch ->Include library – > Manage libraries. On the popup that opens, just search for “rfid” and install the one highlighted in the figure below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/rfidlib.png">

We also need the pub subclient to communicate via the MQTT protocol.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/pubsubclient.jpg">


## The code


