# What is RFID?
Long gone are the days when people used to stand and wait in long checkout lines at the grocery store. Thanks to the Radio Frequency IDentification (RFID) technology. With this RFID based walk-through automatic checkout solution, you can fill up your cart and walk right out the door. No longer will you have to wait as someone rings up each item in your cart one at a time. Instead, the RFID tags attached to items will communicate with RFID reader that will detect every item in the cart and ring each up almost instantly.

For most of our RFID based Arduino projects, RC522 RFID Reader/Writer module is a great choice. It is low power, low cost, pretty rugged, easy to interface with and insanely popular among hobbyists.

## What is RFID technology and how does it work?
RFID or Radio Frequency Identification system consists of two main components, a transponder/tag attached to an object to be identified, and a Transceiver also known as interrogator/Reader.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/How-RFID-Technology-Works-Reader-Writer-System-Tag-Communication.png">

How RFID Technology Works Reader Writer System Tag Communication
A Reader consists of a Radio Frequency module and an antenna which generates high frequency electromagnetic field. On the other hand, the tag is usually a passive device, meaning it doesn’t contain a battery. Instead it contains a microchip that stores and processes information, and an antenna to receive and transmit a signal.


To read the information encoded on a tag, it is placed in close proximity to the Reader (does not need to be within direct line-of-sight of the reader). A Reader generates an electromagnetic field which causes electrons to move through the tag’s antenna and subsequently power the chip.


The powered chip inside the tag then responds by sending its stored information back to the reader in the form of another radio signal. This is called backscatter. The backscatter, or change in the electromagnetic/RF wave, is detected and interpreted by the reader which then sends the data out to a computer or microcontroller.

## MIFARE Classic 1K Memory Layout
The 1K memory of the Tag is organized in 16 sectors (from 0 to 15)Each sector is further devided in to 4 blocks (block 0 to 3).Each block can store 16 bytes of data (from 0 to 15).

That surely tells us we have

_16 sectors x 4 blocks x 16 bytes of data = 1024 bytes = 1K memory_

The whole 1K memory with sectors, blocks and data is highlighted below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/MFRC522-Library-DumpInfo-Memory-Layout.png">

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/3D-Representation-MIFARE-Classic-1K-Memory-Map-Layout.png">

The Block 3 of each sector is called Sector Trailer and contains information called Access Bits to grant read and write access to remaining blocks in a sector. That means only the bottom 3 blocks (block 0, 1 & 2) of each sector are actually available for data storage, meaning we have 48 bytes per 64 byte sector available for our own use.

Also The Block 0 of sector 0 is known as Manufacturer Block/Manufacturer Data contains the IC manufacturer data, and the Unique IDentifier (UID). The Manufacturer Block is highlighted in red below.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/MFRC522-Library-DumpInfo-Manufacturer-Block.png">


