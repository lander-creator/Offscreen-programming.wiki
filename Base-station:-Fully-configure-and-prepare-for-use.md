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
The full code can be found here: [Code](https://github.com/lander-creator/Offscreen-programming/raw/main/esp32_Base_Station.zip)

The code for the base station consists of 4 tabs.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduino4tabs.png">

To explain the code a bit, we are going to explain each tab.
### Tab 1

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab1.png">

The first thing we will do is including some libraries. It provide your sketches with extra functionality.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1lib.png">

Then we will continue our code by defining some constants, more precisely the number of the Slave Select (SS) pin and the number of the reset pin. Taking in consideration the previous electric diagram, I’ve assigned the ESP32 pin 22 as reset pin and pin 21 as Slave Select pin, although I could have used others. We will need to create an object of class MFRC522, which will expose the methods we will need to interact with the RFID reader. We will passas inputs of the constructor both the ssPin and the resetPin variables we just defined.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1rfid.png">

Next we see the wifi ssid & password. The esp32 needs this to be able to connect to the raspberry pi hotspot and to be able to send its mqtt messages.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1wifi.png">

At mqtt id we enter a unique id for each base station. The topic must also always differ. Here you see as topic controlboard1, if you create a second base station it should come to topic controlboard2 and so on.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1mqtt.png">

At broker ip you have to enter the ip address of the raspberry pi. (default is 192.168.0.1)

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1broker.png">

At the GPIO pins you can see which hardware should be connected to which pin. In this way, the program also knows which pin to control.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1gpio.png">

The maximum steps (default 100) means that you record the maximum set number. This means your program can contain between 1 and 100 steps and play them. If you want to include more steps you have to increase the value of maxStep and entered.
MaxStep & entered must have the same value.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1maxStep.png">

Variables means that they have no fixed values ​​but they change during the operation of the code.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1maxvar.png">

During setup, this piece of code is only played once, which includes starting the serial monitor, SPI and the rfid reader. It is also said here what is an input and what an output. The WiFi setup will be run through and the connection to the mqtt broker will be started.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1setup.png">

The void loop is repeated over and over. If the connection is lost, it will be reconnected, and void button function and rfid are always played.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1loop.png">

In the code below, the rfid reader always checks whether a card is present and reads the first character on block 4 of the rfid card. The reading is done once and the card must be out of reading range and back in to read 1 time again.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1rfid1.png">

When the card has been read, the number of the card is compared. If it matches 1 of the known functions, the step is saved and the variable stepnumber goes up 1 value. Then a new card can be scanned.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab1rfid2.png">

### Tab 2
In the second tab you will find the code for the scanned steps to save and replay

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab2.png">

In the void recording the read cards are stored in sequence using an array. When the maximum number of steps is reached, this will be displayed in the serial and the verification LEDs will not light up when a card is scanned.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab2record.png">

With void replay, the recorded array of void record will be played again and you will see the numbers (which are linked to a function) in sequence and will play them again.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab2replay.png">

### Tab 3
Tab 3 contains the code of each function. this contains the visual led display and the code for sending an mqtt message.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab3.png">

The void below is 1 of the function voids, each of which represents a movement. Every movement void is structured the same with the exception of the mqtt message that is sent and the verification led that should light up.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3voor.png">

If the replay button is pressed, void Replay will be played. if nothing has been recorded, the replay led will blink.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3replay.png">

When the reset button is pressed the array entered is set to 0 just like the variable stepnumber.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3reset.png">

### Tab 4
Tab 4 contains the code for the 2 wireless communication.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab4.png">

The first void is for connecting to wifi and retaining the second is for mqtt connection.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab4wifi.png">





