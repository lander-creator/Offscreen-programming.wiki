With the RFID card writer we write a code on the RFID card. This code is linked to a function of the robot. The code is written in block 4 of the RFID card.
## Getting Started
## Install library
To access the library manager in the Arduino IDE and install the mentioned library, you simply need to go to sketch ->Include library – > Manage libraries. On the popup that opens, just search for “rfid” and install the one highlighted in the figure below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/rfidlib.png">

## Wiring
Connect the rfid module to the esp32 as the drawing below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/esp32-mfrc522-connection-diagram.png">

## code
Click [here](https://github.com/lander-creator/Offscreen-programming/raw/main/Write_RFID_Card_message.zip) to download the code. or copy and paste.

```console
#include <SPI.h>
#include <MFRC522.h>
 
#define RST_PIN         22          
#define SS_PIN          21          
 
MFRC522 mfrc522(SS_PIN, RST_PIN);   // Create MFRC522 instance
MFRC522::MIFARE_Key key;
MFRC522::StatusCode status;
  
void setup() {
  Serial.begin(9600);        // Initialize serial communications with the PC
  SPI.begin();               // Init SPI bus
  mfrc522.PCD_Init();        // Init MFRC522 card
  Serial.println(F("Write personal data on a MIFARE PICC "));
}
 
void loop() {
 
  // Prepare key - all keys are set to FFFFFFFFFFFFh at chip delivery from the factory.
  for (byte i = 0; i < 6; i++) key.keyByte[i] = 0xFF;
 
  // Reset the loop if no new card present on the sensor/reader. This saves the entire process when idle.
  if ( ! mfrc522.PICC_IsNewCardPresent()) {
    return;
  }
 
 
  if ( ! mfrc522.PICC_ReadCardSerial()) {
    return;
  }
  
  Serial.setTimeout(20000L);
  /*
   Change the buffr [] with the desired hex message to put the correct message on the rfid card.
   */
  // figure 1 tot 4 in hex
  // forward robot:    0x31,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00
  // backward robot:  0x32,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00
  // left robot:      0x33,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00
  // right robot:      0x34,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00
  byte block = 4;
  byte buffr[] = {0x31,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00};
  writeBytesToBlock(block, buffr);  
 
  Serial.println(" ");
  mfrc522.PICC_HaltA();
  mfrc522.PCD_StopCrypto1();
 
}
 
void writeBytesToBlock(byte block, byte buff[]) {
    status = mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, block, &key, &(mfrc522.uid));
    if (status != MFRC522::STATUS_OK) {
      Serial.print(F("PCD_Authenticate() failed: "));
      Serial.println(mfrc522.GetStatusCodeName(status));
      return;
    }
    else Serial.println(F("PCD_Authenticate() success: "));
  
    // Write block
    status = mfrc522.MIFARE_Write(block, buff, 16);
    if (status != MFRC522::STATUS_OK) {
      Serial.print(F("MIFARE_Write() failed: "));
      Serial.println(mfrc522.GetStatusCodeName(status));
      return;
    }
    else Serial.println(F("MIFARE_Write() success: "));
}
```