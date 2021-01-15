With the RFID card writer we write a code on the RFID card. This code is linked to a function of the robot. The code is written in block 4 of the RFID card.
## Instructions

1. Open Arduino IDE
2. Select the COM port.
3. Change the buffr [] with the desired hex message to put the correct message on the rfid card.
4. Connect the rfid module to the esp32 as the drawing below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp32-mfrc522-connection-diagram.png">

5. Upload the sketch to the esp32 and open the serial monitor.
6. Hold a rfid card on the rfid module to write the selected code.