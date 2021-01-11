## Getting Started
## Step 1: Install Raspberry Pi OS on sd card
To flash the downloaded image onto your SD card we're going use Etcher, a simple, cross-platform SD card writer and validator. Once you have Etcher installed, start it up. To give Etcher access to your SD card, your system may prompt you to grant administrative privileges.

To create a bootable balenaOS SD card, follow these steps:

1. Click Select image and find your Raspberry Pi OS image file.
2. If you haven't already done so, insert your SD card into your computer. Etcher will automatically detect it. If you have more than one SD card inserted, you will need to select the appropriate one.
3. Click the Flash! button.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/etcher.gif">

Etcher will prepare a bootable SD card and validate that it was flashed correctly. This can take roughly 3 or more minutes, depending on the quality of your SD card. You'll receive a notification when it completes, and Etcher will safely eject the SD card for you.

**Note:** You can burn several SD cards with the same image file, and all the devices will boot and provision into your application's fleet. You can also disable the auto-ejecting or validation steps from the Etcher settings panel.

Insert the SD card into your Raspberry Pi 4. Now power up the Raspberry Pi 4 by inserting the USB-C cable.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/insert-sd.gif">

## Step 2: Start Raspberry Pi
Plug the power supply into a socket and connect it to your Raspberry Pi’s power port.
You should see a red LED light up on the Raspberry Pi, which indicates that Raspberry Pi is connected to power. As it starts up (this is also called booting), you will see raspberries appear in the top left-hand corner of your screen.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/raspberries.png">

After a few seconds the Raspberry Pi OS desktop will appear.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/pi-desktop.png">

When you start your Raspberry Pi for the first time, the Welcome to Raspberry Pi application will pop up and guide you through the initial setup.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz.png">

Click on Next to start the setup.

Set your Country, Language, and Timezone, then click on Next again.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz2.PNG">

Enter a new password for your Raspberry Pi and click on Next.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz3.PNG">

Connect to your wireless network by selecting its name, entering the password, and clicking on Next.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz4.PNG">

**Note:** If your model of Raspberry Pi doesn’t have wireless connectivity, you won’t see this screen.

**Note:** Wait until the wireless connection icon appears and the correct time is shown before trying to update the software.

Click on Next, and let the wizard check for updates to Raspberry Pi OS and install them (this might take a little while).

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz6.PNG">

Click on Restart to finish the setup.
**Note:** You will only need to reboot if that’s necessary to complete an update.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/piwiz7b.png">

When the pi is restarted, go to the main menu and open the Raspberry Pi Configuration tool.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/pi-configuration-menu.png">

Select the Interfaces tab and ensure that everything is enabled except remote GPIO:

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/pi-configuration-interfaces-annotated1.png">

## Step 3: Open terminal
Open the Raspberry Pi Terminal or use Putty. [SSH using Windows](https://www.raspberrypi.org/documentation/remote-access/ssh/windows.md)
## Step 4: update & upgrade
```console
sudo apt-get update
sudo apt-get upgrade -y
```
## Step 5: Install all necessary packages
Install for MQTT Broker
```console
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto.service
mosquitto -v
hostname -I
```
Install for Node-red
```console
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
sudo systemctl enable nodered.service
node-red-restart
```
Install for hotspot
```console
sudo apt install hostapd -y
sudo apt install dnsmasq -y
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent
```
## Step 6: import nodes and flow in node red
With Node-RED running, open the editor in a web browser.

If you are using a browser on the same computer that is running Node-RED, you can access it with the url: http://localhost:1880.

If you are using a browser on another computer, you will need to use the ip address of the computer running Node-RED: `http://<ip-address>:1880`.

From the menu button (the three white stripes) on the top right of your Node-RED webpapge, click on ‘Manage palette’.
This will change the palette menu on the left of your layout.
From this new menu you can see what Nodes you currently have installed and you can install new Nodes.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/node%20red.png">

To find new Nodes, click on the ‘Install’ tab (just under the red ‘Done’ button).

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/node%20red%202.png">

There you can do a search for what you think the Node might be called. For the most part, they are pretty sensibly named. You are probably going to find the Node you are looking for, or not. Not every bit of software as a service or hardware has Node-RED Nodes built yet for them.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/node%20red%203.png">

If you find what you want, click on the ‘Install’ button for that Node and wait till it is installed.
In this screen shot, I have done a search for ‘ping’ and you can see that I have two different Ping nodes already installed and one not installed.
The nodes that we neet to install are :

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/node%20red%204.png">

After we have installed the necessary nodes we can import the flow.
1. You will need to copy the flow JSON code using CRTL+C.
```console
[{"id":"25f3d7f6.b16be8","type":"tab","label":"Flow 1","disabled":false,"info":""},{"id":"613c8ba0.70a9c4","type":"group","z":"25f3d7f6.b16be8","style":{"stroke":"#999999","stroke-opacity":"1","fill":"none","fill-opacity":"1","label":true,"label-position":"nw","color":"#a4a4a4"},"nodes":["25f47d5.0cb5682","e9c12dc.f1422d","95102f34.11e88","b609e45b.551eb8","cf43d38a.297ab"],"x":34,"y":79,"w":172,"h":242},{"id":"2b083fde.6374e","type":"change","z":"25f3d7f6.b16be8","name":"Set Flowstate","rules":[{"t":"set","p":"state","pt":"flow","to":"payload","tot":"msg"}],"action":"","property":"","from":"","to":"","reg":false,"x":380,"y":160,"wires":[[]]},{"id":"83079fb6.f63f2","type":"gate","z":"25f3d7f6.b16be8","name":"","controlTopic":"control","defaultState":"closed","openCmd":"open","closeCmd":"close","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":450,"y":540,"wires":[["f88fbded.99d93"]]},{"id":"cd73ed4c.a27fc","type":"gate","z":"25f3d7f6.b16be8","name":"","controlTopic":"control","defaultState":"closed","openCmd":"open","closeCmd":"close","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":450,"y":600,"wires":[["f88fbded.99d93"]]},{"id":"f14c93bf.537b2","type":"switch","z":"25f3d7f6.b16be8","name":"","property":"state","propertyType":"flow","rules":[{"t":"eq","v":"1","vt":"str"},{"t":"eq","v":"2","vt":"str"},{"t":"eq","v":"3","vt":"str"},{"t":"eq","v":"4","vt":"str"}],"checkall":"true","repair":false,"outputs":4,"x":270,"y":380,"wires":[["83079fb6.f63f2"],["cd73ed4c.a27fc"],["48ed94b6.35784c"],["b183303b.1bf04"]]},{"id":"9608d1b1.6623a","type":"switch","z":"25f3d7f6.b16be8","name":"","property":"state","propertyType":"flow","rules":[{"t":"neq","v":"1","vt":"str"},{"t":"neq","v":"2","vt":"str"},{"t":"neq","v":"3","vt":"str"},{"t":"neq","v":"4","vt":"str"}],"checkall":"true","repair":false,"outputs":4,"x":270,"y":460,"wires":[["83079fb6.f63f2"],["cd73ed4c.a27fc"],["48ed94b6.35784c"],["b183303b.1bf04"]]},{"id":"bedbba9.b46ab48","type":"inject","z":"25f3d7f6.b16be8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"0.1","crontab":"","once":true,"onceDelay":0.1,"topic":"control","payload":"close","payloadType":"str","x":120,"y":460,"wires":[["9608d1b1.6623a"]]},{"id":"c8b01913.991698","type":"inject","z":"25f3d7f6.b16be8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"0.1","crontab":"","once":true,"onceDelay":0.1,"topic":"control","payload":"open","payloadType":"str","x":120,"y":380,"wires":[["f14c93bf.537b2"]]},{"id":"afa57c4a.1b251","type":"mqtt in","z":"25f3d7f6.b16be8","name":"","topic":"Board1","qos":"2","datatype":"auto","broker":"3af31a50.851b56","x":100,"y":540,"wires":[["83079fb6.f63f2"]]},{"id":"48ed94b6.35784c","type":"gate","z":"25f3d7f6.b16be8","name":"","controlTopic":"control","defaultState":"closed","openCmd":"open","closeCmd":"close","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":450,"y":660,"wires":[["f88fbded.99d93"]]},{"id":"b183303b.1bf04","type":"gate","z":"25f3d7f6.b16be8","name":"","controlTopic":"control","defaultState":"closed","openCmd":"open","closeCmd":"close","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":450,"y":720,"wires":[["f88fbded.99d93"]]},{"id":"72111dda.9ced74","type":"mqtt in","z":"25f3d7f6.b16be8","name":"","topic":"Board2","qos":"2","datatype":"auto","broker":"3af31a50.851b56","x":100,"y":600,"wires":[["cd73ed4c.a27fc"]]},{"id":"df65105a.938bc","type":"mqtt in","z":"25f3d7f6.b16be8","name":"","topic":"Board3","qos":"2","datatype":"auto","broker":"3af31a50.851b56","x":100,"y":660,"wires":[["48ed94b6.35784c"]]},{"id":"ef850d21.a4088","type":"mqtt in","z":"25f3d7f6.b16be8","name":"","topic":"Board4","qos":"2","datatype":"auto","broker":"3af31a50.851b56","x":100,"y":720,"wires":[["b183303b.1bf04"]]},{"id":"f88fbded.99d93","type":"mqtt out","z":"25f3d7f6.b16be8","name":"","topic":"Robot","qos":"2","retain":"true","broker":"3af31a50.851b56","x":650,"y":620,"wires":[]},{"id":"31e41450.ca029c","type":"ui_text","z":"25f3d7f6.b16be8","group":"167364c9.528973","order":1,"width":0,"height":0,"name":"","label":"Active: ","format":"{{msg.topic}}","layout":"row-center","x":350,"y":80,"wires":[]},{"id":"3caaedf7.edf802","type":"inject","z":"25f3d7f6.b16be8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":true,"onceDelay":0.1,"topic":"","payload":"0","payloadType":"num","x":130,"y":40,"wires":[["2b083fde.6374e","31e41450.ca029c"]]},{"id":"25f47d5.0cb5682","type":"ui_button","z":"25f3d7f6.b16be8","g":"613c8ba0.70a9c4","name":"","group":"167364c9.528973","order":4,"width":6,"height":1,"passthru":false,"label":"Button1","tooltip":"","color":"","bgcolor":"","icon":"","payload":"1","payloadType":"str","topic":"Board1","x":120,"y":160,"wires":[["31e41450.ca029c","2b083fde.6374e"]]},{"id":"e9c12dc.f1422d","type":"ui_button","z":"25f3d7f6.b16be8","g":"613c8ba0.70a9c4","name":"","group":"167364c9.528973","order":5,"width":6,"height":1,"passthru":false,"label":"Button2","tooltip":"","color":"","bgcolor":"","icon":"","payload":"2","payloadType":"str","topic":"Board2","x":120,"y":200,"wires":[["31e41450.ca029c","2b083fde.6374e"]]},{"id":"95102f34.11e88","type":"ui_button","z":"25f3d7f6.b16be8","g":"613c8ba0.70a9c4","name":"","group":"167364c9.528973","order":6,"width":6,"height":1,"passthru":false,"label":"Button3","tooltip":"","color":"","bgcolor":"","icon":"","payload":"3","payloadType":"str","topic":"Board3","x":120,"y":240,"wires":[["31e41450.ca029c","2b083fde.6374e"]]},{"id":"b609e45b.551eb8","type":"ui_button","z":"25f3d7f6.b16be8","g":"613c8ba0.70a9c4","name":"","group":"167364c9.528973","order":7,"width":6,"height":1,"passthru":false,"label":"Button4","tooltip":"","color":"","bgcolor":"","icon":"","payload":"4","payloadType":"str","topic":"Board4","x":120,"y":280,"wires":[["31e41450.ca029c","2b083fde.6374e"]]},{"id":"cf43d38a.297ab","type":"ui_button","z":"25f3d7f6.b16be8","g":"613c8ba0.70a9c4","name":"","group":"167364c9.528973","order":3,"width":0,"height":0,"passthru":false,"label":"Reset","tooltip":"","color":"","bgcolor":"","icon":"","payload":"0","payloadType":"str","topic":"Reset","x":110,"y":120,"wires":[["6ae90a4e.3b3c94"]]},{"id":"6ae90a4e.3b3c94","type":"mqtt out","z":"25f3d7f6.b16be8","name":"","topic":"Robot","qos":"2","retain":"true","broker":"3af31a50.851b56","x":570,"y":120,"wires":[]},{"id":"ee7aa33e.4bcb6","type":"mqtt in","z":"25f3d7f6.b16be8","name":"","topic":"robot/state","qos":"2","datatype":"auto","broker":"3af31a50.851b56","x":470,"y":300,"wires":[["c309c278.8be14"]]},{"id":"c309c278.8be14","type":"ui_text","z":"25f3d7f6.b16be8","group":"167364c9.528973","order":2,"width":0,"height":0,"name":"","label":"Last action","format":"{{msg.payload}}","layout":"col-center","x":650,"y":300,"wires":[]},{"id":"3af31a50.851b56","type":"mqtt-broker","name":"local","broker":"localhost","port":"1883","clientid":"","usetls":false,"compatmode":false,"keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthPayload":"","closeTopic":"","closeQos":"0","closePayload":"","willTopic":"","willQos":"0","willPayload":""},{"id":"167364c9.528973","type":"ui_group","name":"Group1","tab":"95f46fbc.80e64","order":1,"disp":false,"width":"6","collapse":false},{"id":"95f46fbc.80e64","type":"ui_tab","name":"physical programming","icon":"dashboard","order":3,"disabled":false,"hidden":false}]
```
2. You then go to Menu>import>clipboard and paste the file into the window.
3. You can import the flow into an existing flow or into a new flow.
4. Click the import button to complete the import.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/editor-import.png">

After importing you will see do flow, to activate it we still have to click Deploy.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/imported%20flow.png">


After we have pressed Deploy you will see the nodes display their status. If everything shows connected, everything is done correctly.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/node%20red%20flow.png">


Now that everything is connected, we can test the dashboard. You do this by going to: http://localhost:1880/ui or `http://<ip-address>:1880/ui`.

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/nodedash.png">

Now that the dashboard is also working, we can start on the last step: raspberry pi hotspot.

## Step 7: install the wifi hotspot (Pi-Ap)
To install the hotspot you need to copy this git repositry.
```console
git clone https://github.com/f1linux/pi-ap
```
Change working path to:
```console
cd pi-ap
```
because we need a hotspot without internet we need to edit the install.sh file a bit.
```console
sudo nano install.sh
```
edit eth0 to wlan0

<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/install-sh.png">

save and exit

Edit default values in "variables.sh" file. Although pi-ap will probably "just-work" without changing anything (assuming you're not using same subnet as the Pi's 192.168.0.0/28 used to assign AP clients IPs). Change the SSID & APWPASSWD variables:
```console
sudo nano variables.sh
```
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/SSID%26PASS.png">

 _**!!!!! Change ssid to Robot-WiFi and password to 123456789 !!!!!**_
save and exit

now install the hotspot
```console
cd /pi-ap
sudo chmod 755 install.sh

# To run your script, enter:
sudo ./install.sh
```

Press enter to make the hotspot.
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/enter.png">

When the script is done the Rpi will reboot


