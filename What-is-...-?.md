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



# What is MQTT?
MQTT stands for Message Queuing Telemetry Transport.
It is a lightweight publish and subscribe system where you can publish and receive messages as a client.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/publish-and-subscribe.jpg">

MQTT is a simple messaging protocol, designed for constrained devices with low-bandwidth. So, it’s the perfect solution for Internet of Things applications. MQTT allows you to send commands to control outputs, read and publish data from sensor nodes and much more.

Therefore, it makes it really easy to establish a communication between multiple devices.

## MQTT Basic Concepts
In MQTT there are a few basic concepts that you need to understand:

* Publish/Subscribe
* Messages
* Topics
* Broker

### MQTT – Publish/Subscribe
The first concept is the publish and subscribe system. In a publish and subscribe system, a device can publish a message on a topic, or it can be subscribed to a particular topic to receive messages

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/publish-subscribe.png">

* For example Device 1 publishes on a topic.
* Device 2 is subscribed to the same topic as device 1 is publishing in.
* So, device 2 receives the message.

### MQTT – Messages
Messages are the information that you want to exchange between your devices. Whether it’s a command or data.

### MQTT – Topics
Another important concept are the topics. Topics are the way you register interest for incoming messages or how you specify where you want to publish the message.

Topics are represented with strings separated by a forward slash. Each forward slash indicates a topic level. Here’s an example on how you would create a topic for a lamp in your home office:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/5mqtt-topics.jpg">

**Note**: topics are case-sensitive, which makes these two topics different:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/7case-sensitive-300x188.jpg">

If you would like to turn on a lamp in your home office using MQTT you can imagine the following scenario:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/publish-subscribe-example.png">

1. You have a device that publishes “on” and “off” messages on the home/office/lamp topic.
2. You have a device that controls a lamp (it can be an ESP32, ESP8266, or any other board). The ESP32 that controls your lamp, is subscribed to that topic: home/office/lamp.
3. So, when a new message is published on that topic, the ESP32 receives the “on” or “off” message and turns the lamp on or off.
This first device, can be an ESP32, an ESP8266, or an Home Automation controller platform like Node-RED, Home Assistant, Domoticz, or OpenHAB, for example.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/device1.png">

### MQTT – Broker
At last, you also need to be aware of the term broker.

The broker is primarily responsible for receiving all messages, filtering the messages, decide who is interested in them and then publishing the message to all subscribed clients.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/mqtt_broker.png">

There are several brokers you can use. In our project we use the Mosquitto broker which can be installed in the Raspberry Pi. Alternatively, you can use a cloud MQTT broker.

# What is NodeRed?
Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways.

It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click.

## Browser-based flow editing

Node-RED provides a browser-based flow editor that makes it easy to wire together flows using the wide range of nodes in the palette. Flows can be then deployed to the runtime in a single-click. flow-based programming is a way of describing an application’s behavior as a network of black-boxes, or “nodes” as they are called in Node-RED. Each node has a well-defined purpose; it is given some data, it does something with that data and then it passes that data on. The network is responsible for the flow of data between the nodes.

![](https://nodered.org/images/nr-image-1.png)

JavaScript functions can be created within the editor using a rich text editor.

A built-in library allows you to save useful functions, templates or flows for re-use.
## Built on Node.js
The light-weight runtime is built on Node.js, taking full advantage of its event-driven, non-blocking model. This makes it ideal to run at the edge of the network on low-cost hardware such as the Raspberry Pi as well as in the cloud.

Node-RED consists of a Node.js based runtime that you point a web browser at to access the flow editor. Within the browser you create your application by dragging nodes from your palette into a workspace and start to wire them together. With a single click, the application is deployed back to the runtime where it is run.

With over 225,000 modules in Node's package repository, it is easy to extend the range of palette nodes to add new capabilities.

## Social Development
The flows created in Node-RED are stored using JSON which can be easily imported and exported for sharing with others.

An online flow library allows you to share your best flows with the world.

![](https://nodered.org/images/nr-image-3.png)