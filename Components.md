 # Component list
## Base station
 Component | Amount  
------|---------
esp32 | 1
RFID MFRC522 | 1
push buttons | 2
LED's | 6
resistors | 8

## control station
 Component | Amount  
------|---------
Raspberry Pi 4b with Raspberry Pi OS (previously called Raspbian) | 1
16GB or larger microSD card | 1

## Robot
the robot is now simulated via xojo and an arduino nano IoT with LEDs

 Component | Amount  
------|---------
Arduino nano 33 iot | 1
LED's | 4

# Control station
## Raspberry Pi 4b with Raspberry Pi OS (previously called Raspbian)
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/raspberry.png" width="300">
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/raspbian.png" width="400">

The raspberry pi is the heart of the project. The various applications and scripts run on this and all hardware is connected to it, 
Raspberry Pi OS (previously called Raspbian) is used for the operating system of the Raspberry Pi.

### Specifications
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/specraspberry.png" width="500">

* Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
* 2GB, 4GB or 8GB LPDDR4-3200 SDRAM (depending on model)
* 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
* Gigabit Ethernet
* 2 USB 3.0 ports; 2 USB 2.0 ports.
* Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
* 2 × micro-HDMI ports (up to 4kp60 supported)
* 2-lane MIPI DSI display port
* 2-lane MIPI CSI camera port
* 4-pole stereo audio and composite video port
* H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
* OpenGL ES 3.0 graphics
* Micro-SD card slot for loading operating system and data storage
* 5V DC via USB-C connector
* 5V DC via GPIO header
* Power over Ethernet (PoE) enabled (requires separate PoE HAT)
* Operating temperature: 0 – 50 degrees C ambient

# Base station
## esp32

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp32.jpg">

### Specifications – ESP32 DEVKIT V1 DOIT
* Number of cores:	2 (dual core)
* Wi-Fi:	2.4 GHz up to 150 Mbits/s
* Bluetooth:	BLE (Bluetooth Low Energy) and legacy Bluetooth
* Architecture:	32 bits
* Clock frequency:	Up to 240 MHz
* RAM:	512 KB
* Pins:	30 or 36 (depends on the model)
* Peripherals:	Capacitive touch, ADC (analog to digital converter), DAC (digital to analog converter), I2C (Inter-Integrated Circuit), UART (universal asynchronous receiver/transmitter), CAN 2.0 (Controller Area Netwokr), SPI (Serial Peripheral Interface), I2S (Integrated Inter-IC Sound), RMII (Reduced Media-Independent Interface), PWM (pulse width modulation), and more.
### pinout

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/ESP32.png">


## RC522 RFID module

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/RC522.jpg" width="500">

The RC522 RFID Reader module is designed to create a 13.56MHz electromagnetic field that it uses to communicate with the RFID tags (ISO 14443A standard tags). The reader can communicate with a microcontroller over a 4-pin Serial Peripheral Interface (SPI) with a maximum data rate of 10Mbps. It also supports communication over I2C and UART protocols.

The module comes with an interrupt pin. It is handy because instead of constantly asking the RFID module “is there a card in view yet? “, the module will alert us when a tag comes into its vicinity.

### specifications:

* Frequency Range: 	13.56 MHz ISM Band
* Host Interface:	SPI / I2C / UART
* Operating Supply Voltage:	2.5 V to 3.3 V
* Max. Operating Current:	13-26mA
* Min. Current(Power down):	10µA
* Logic Inputs:	5V Tolerant
* Read Range:	5 cm

### Pinout

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/RC522-Pinout.png" width="400">


## LED
We need 6 LEDs for 1 base station. 1 red for recording status, 1 yellow for replay status and 4 green for input verification.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/led.png">

## Push Button
The base station requires 2 push buttons. There is 1 left to reset and the other to play the recording.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/push.jpg">

## Resistor
We also need resistors for the push buttons and the LEDs. The resistors have a value of 2200 Ohm. In total we need 8 resistors/board.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/resistor.jpg">
