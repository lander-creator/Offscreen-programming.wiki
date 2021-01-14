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

**The code of tab 1**

```console
/*
 Record and Replay of the recorded sequence with 4 rfid Tags.

 INSTRUCTIONS
 1, show the tags in the sequence you want, It will be automatically saved.
 2, The default maximum steps are 10. 
 3, if you want to play the recorded sequence press the play button. (the memory led turns on)
 4, the recording will be saved until you press the reset button.(red will flash and memory led turn off)
 5, Now you can play a new sequence.
*/
// library
#include <WiFi.h>
#include <PubSubClient.h>
#include <SPI.h>
#include <MFRC522.h>
//-------------------------------------------------------------------------------
//                              RFID
#define SS_PIN 21
#define RST_PIN 22
MFRC522 mfrc522(SS_PIN, RST_PIN);   // Create MFRC522 instance.
MFRC522::MIFARE_Key key;
MFRC522::StatusCode status;
//-------------------------------------------------------------------------------
//                              WiFi
const char* ssid = "Robot-WiFi";   // name of your WiFi network
const char *password = "123456789"; // password of the WiFi network
//-------------------------------------------------------------------------------
//                         MQTT ID & TOPIC
const char *ID = "Robot";  // Name of our device, must be unique
const char *TOPIC1 = "controlBoard1";  // Topic to subcribe to
//-------------------------------------------------------------------------------
//                            broker IP
IPAddress broker(192,168,0,1); // IP address of your MQTT broker eg. 192.168.1.50
WiFiClient wclient;
PubSubClient client(wclient); // Setup MQTT client
//-------------------------------------------------------------------------------
                            //GPIO-PINS
//input 
const int playbutton = 26; //play the array
const int resetbutton = 25; //reset entered sequence
//output
const int LED[] = {33,14,13,32}; //Control led input(33=voor, 14=achter, 13=links, 32=rechts)
const int memoryLed = 27; //green LED is pin 27
const int Red = 12; //red LED is on pin 12
//-------------------------------------------------------------------------------
//                     Maximum steps for recording
int MAXStep = 100; //MAXStep & entered must be the same number.
int entered[100];              
//-------------------------------------------------------------------------------
//                            Variables
void checkEntered1(int button);                
int buttonPushCounter = 0;   // counter for the number of button presses
int maximumSteps = 0;
int stepnumber = 0;
int replay = 0;
int one = 1;
//-------------------------------------------------------------------------------
                
void setup(){ //run once at sketch startup
  Serial.begin(9600); //begin Serial
  
  // RFID setup
  SPI.begin();                                                  // Init SPI bus
  mfrc522.PCD_Init();                                              // Init MFRC522 card
  Serial.println(F("Read personal data on a MIFARE PICC:"));    //shows in serial that it is ready to read

  pinMode(playbutton, INPUT); //playbutton is an input
  digitalWrite(playbutton,HIGH);
  pinMode(resetbutton, INPUT); //resetbutton is an input
  digitalWrite(resetbutton,HIGH);
  pinMode(Red, OUTPUT); //the red LED is an output
  pinMode(memoryLed, OUTPUT); // the memoryLed is an output
  digitalWrite(Red, LOW); //turn the red LED on
  for (int i = 0; i < 9;i++){   //work through the first 10 steps 
    Serial.println(entered[i]); //print 10 elements of the entered[]
                                //Allow the control leds to work properly 
    pinMode(LED[i],OUTPUT);
  }
  //run setup wifi
  setup_wifi(); // Connect to network
  client.setServer(broker, 1883);
}

void loop(){
  // mqtt (re)connect
  if (!client.connected())  // Reconnect if connection is lost
  {
    reconnect();
  }
  client.loop();
  buttonfunctie();
  rfid();
}

void rfid(){
// begin RFID
// Look for new cards
 // Prepare key - all keys are set to FFFFFFFFFFFFh at chip delivery from the factory.
  for (byte i = 0; i < 6; i++) key.keyByte[i] = 0xFF;
   
  byte block;
  byte len;
  // Reset the loop if no new card present on the sensor/reader. This saves the entire process when idle.
  if ( ! mfrc522.PICC_IsNewCardPresent()) {
    return;
  } 
  // Select one of the cards
  if ( ! mfrc522.PICC_ReadCardSerial()) {
    return;
  } 
  Serial.println(F("**Card Detected:**")); 
  byte buffer1[18]; 
  block = 4;
  len = 18;
 
  status = mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, 4, &key, &(mfrc522.uid));
  if (status != MFRC522::STATUS_OK) {
    Serial.print(F("Authentication failed: "));
    Serial.println(mfrc522.GetStatusCodeName(status));
  } 
  status = mfrc522.MIFARE_Read(block, buffer1, &len);
  if (status != MFRC522::STATUS_OK) {
    Serial.print(F("Reading failed: "));
    Serial.println(mfrc522.GetStatusCodeName(status));
  }
   
  String value = "";
  for (uint8_t i = 0; i < 1; i++) //Looks only to the first caracter in the message.
  {                               //If the message on the card has more caracters replace the 1.
      value += (char)buffer1[i];    
  }
  value.trim();
  Serial.println(value); 
  mfrc522.PICC_HaltA();
  mfrc522.PCD_StopCrypto1();

  if (value == "1"){ //if button1 is pressed
    StepRecording(1); //call checkEntered and pass it a 1
    stepnumber ++;  
    delay(250);//wait, needed for correct functioning, otherwise
  }
  else if (value == "2"){ //if button2 is pressed
    StepRecording(2); //call checkEntered1 and pass it a 2
    stepnumber ++;   
    delay(250); //wait  
  }
  else if (value == "3"){ //if button3 is pressed
    StepRecording(3); //call checkEntered1 and pass it a 3
    stepnumber ++;   
    delay(250); //wait  
  }
  else if (value == "4"){ //if button4 is pressed
    StepRecording(4); //call checkEntered1 and pass it a 4
    stepnumber ++;  
    delay(250); //wait  
  }
   Serial.println(F("\n**End Reading**\n"));
}
```
### Tab 2
In the second tab you will find the code for the scanned steps to save and replay

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab2.png">

In the void recording the read cards are stored in sequence using an array. When the maximum number of steps is reached, this will be displayed in the serial and the verification LEDs will not light up when a card is scanned.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab2record.png">

With void replay, the recorded array of void record will be played again and you will see the numbers (which are linked to a function) in sequence and will play them again.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab2replay.png">


**The code of tab 2**
```console
void StepRecording(int button){ //check the first element of the entered[] array
  if (replay == 1 || maximumSteps == 1){
    digitalWrite(LED[button-1],LOW);} 
  else{
    digitalWrite(LED[button-1],HIGH);
    delay(200);
    digitalWrite(LED[button-1],LOW);
    if (entered[stepnumber] != 0){ //if it is not a zero, i.e. it has already been inputted  
      }
    if(entered[stepnumber] == 0){ //if it is zero, i.e. if it hasn't been defined with a button yet
      entered[stepnumber] = button; //set the first element as the button that has been pressed
      Serial.print(stepnumber);Serial.print(": ");Serial.println(entered[stepnumber]); //for debugging
    } 
  }
  if (stepnumber == MAXStep){
    maximumSteps = 1;
    Serial.print("MAX steps ");
  }
}

void Replay(){
  digitalWrite(memoryLed,HIGH);
  replay = 1;
  for (int i = 0; i < stepnumber; i++){ //these lines play the recorded steps
    Serial.println(entered[i]);
    delay(10);
  
    if ((entered[i]== 1)){vooruit();}
    else if ((entered[i]== 2)){achteruit();}
    else if ((entered[i]== 3)){links();}
    else if ((entered[i]== 4)){rechts();}
    if (digitalRead(resetbutton) == HIGH){
      entered_reset();
      break;
    }
  }
   
  loop(); //return to loop() (not really necessary)
  close_all();
  } 
```

### Tab 3
Tab 3 contains the code of each function. this contains the visual led display and the code for sending an mqtt message.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab3.png">

The void below is 1 of the function voids, each of which represents a movement. Every movement void is structured the same with the exception of the mqtt message that is sent and the verification led that should light up.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3voor.png">

If the replay button is pressed, void Replay will be played. if nothing has been recorded, the replay led will blink.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3replay.png">

When the reset button is pressed the array entered is set to 0 just like the variable stepnumber.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab3reset.png">


**The code of tab 3**

```console
void vooruit(){
  digitalWrite(Red, LOW); // turn the red LED off
  digitalWrite(LED[0],HIGH);
  delay(500); //wait for a bit
  digitalWrite(LED[0],LOW);
  delay(500); //wait for a bit
  char* message = "voor";
  int length = strlen(message);
  boolean retained = true;
  client.publish(TOPIC1,(byte*)message,length,retained);
  Serial.println((String)TOPIC1 + " => V");
}
void achteruit(){
  digitalWrite(Red, LOW); // turn the red LED off
  digitalWrite(LED[1],HIGH);
  delay(500); //wait for a bit
  digitalWrite(LED[1],LOW);
  delay(500); //wait for a bit
  char* message = "achter";
  int length = strlen(message);
  boolean retained = true;
  client.publish(TOPIC1,(byte*)message,length,retained);
  Serial.println((String)TOPIC1 + " => A"); 
}
void links(){
  digitalWrite(Red, LOW); // turn the red LED off
  digitalWrite(LED[2],HIGH);
  delay(500); //wait for a bit
  digitalWrite(LED[2],LOW);
  delay(500); //wait for a bit
  char* message = "links";
  int length = strlen(message);
  boolean retained = true;
  client.publish(TOPIC1,(byte*)message,length,retained);
  Serial.println((String)TOPIC1 + " => L");
}
void rechts(){
  digitalWrite(Red, LOW); // turn the red LED off
  digitalWrite(LED[3],HIGH);
  delay(500); //wait for a bit
  digitalWrite(LED[3],LOW);
  delay(500); //wait for a bit
  char* message = "rechts";
  int length = strlen(message);
  boolean retained = true;
  client.publish(TOPIC1,(byte*)message,length,retained);
  Serial.println((String)TOPIC1 + " => R");
}
void buttonfunctie(){
 if (entered[0] != 0 && digitalRead(playbutton) == HIGH){
    Replay(); //call the Replay function
 }
 else if (entered[0] == 0 && digitalRead(playbutton) == HIGH){
  digitalWrite(memoryLed, HIGH);
  delay(50);
  digitalWrite(memoryLed, LOW);
  delay(50);
  digitalWrite(memoryLed, HIGH);
  delay(50);
  digitalWrite(memoryLed, LOW);
 }
 if (digitalRead(resetbutton) == HIGH){
    entered_reset(); //call the entered_reset function 
 }
}
void entered_reset(){
  digitalWrite(memoryLed,LOW);    
  digitalWrite(Red,HIGH); 
  digitalWrite(Red,LOW);
  delay(100);
  digitalWrite(Red,HIGH);
  delay(100);
  digitalWrite(Red,LOW);
  Serial.println("Red OFF");
  for (int i = 0; i < stepnumber; i++){ //this next loop is for debugging
    entered[i] = 0;
  }
  maximumSteps = 0;
  replay = 0;
  stepnumber = 0;
  char* message = "reset";
  int length = strlen(message);
  boolean retained = true;
  client.publish(TOPIC1,(byte*)message,length,retained);
  Serial.println((String)TOPIC1 + " => RST");    
}

void close_all(){
  digitalWrite(LED[0],LOW);
  digitalWrite(LED[1],LOW);
  digitalWrite(LED[2],LOW);
  digitalWrite(LED[3],LOW);
}
```

### Tab 4
Tab 4 contains the code for the 2 wireless communication.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/arduinotab4.png">

The first void is for connecting to wifi and retaining the second is for mqtt connection.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/tab4wifi.png">

**The code of tab 4**

```console
// Connect to WiFi network
void setup_wifi() {
  Serial.print("\nConnecting to ");
  Serial.println(ssid);

  WiFi.begin(ssid, password); // Connect to network

  while (WiFi.status() != WL_CONNECTED) { // Wait for connection
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi connected");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
}

// Reconnect to client
void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    // Attempt to connect
    if (client.connect(ID)) {
      Serial.println("connected");
      Serial.print("Publishing to: ");
      Serial.println(TOPIC1);
      Serial.println('\n');

    } else {
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}
```



