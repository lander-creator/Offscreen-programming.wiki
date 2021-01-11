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
[{"id":"1e3af94f.280757","type":"tab","label":"Control basisstations","disabled":false,"info":""},{"id":"9595c838.f9f828","type":"mqtt in","z":"1e3af94f.280757","name":"","topic":"controlBoard1","qos":"1","datatype":"auto","broker":"d2b469fd.d3a428","x":250,"y":160,"wires":[["22590b54.caa694"]]},{"id":"22590b54.caa694","type":"gate","z":"1e3af94f.280757","name":"control board 1","controlTopic":"switch1","defaultState":"closed","openCmd":"true","closeCmd":"false","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":460,"y":140,"wires":[["279470c9.fd62e"]]},{"id":"615f21ad.c6133","type":"ui_switch","z":"1e3af94f.280757","name":"","label":"control board 1","tooltip":"","group":"d0324dfd.0eb1f","order":0,"width":0,"height":0,"passthru":true,"decouple":"false","topic":"switch1","style":"","onvalue":"true","onvalueType":"bool","onicon":"","oncolor":"","offvalue":"false","offvalueType":"bool","officon":"","offcolor":"","x":260,"y":100,"wires":[["22590b54.caa694","6a025b56.0850b4"]]},{"id":"279470c9.fd62e","type":"mqtt out","z":"1e3af94f.280757","name":"","topic":"robot/move","qos":"","retain":"","broker":"d2b469fd.d3a428","x":710,"y":420,"wires":[]},{"id":"793412cd.ccd7cc","type":"comment","z":"1e3af94f.280757","name":"Basisstation 1","info":"","x":250,"y":40,"wires":[]},{"id":"a869f793.13f958","type":"comment","z":"1e3af94f.280757","name":"Basisstation 2","info":"","x":250,"y":240,"wires":[]},{"id":"d2931b9.dc4f8e8","type":"mqtt in","z":"1e3af94f.280757","name":"","topic":"controlBoard2","qos":"1","datatype":"auto","broker":"d2b469fd.d3a428","x":250,"y":360,"wires":[["34085d23.5d8af2"]]},{"id":"34085d23.5d8af2","type":"gate","z":"1e3af94f.280757","name":"control board 2","controlTopic":"switch2","defaultState":"closed","openCmd":"true","closeCmd":"false","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":460,"y":340,"wires":[["279470c9.fd62e"]]},{"id":"f4b34f9b.2fcbe","type":"ui_switch","z":"1e3af94f.280757","name":"","label":"control board 2","tooltip":"","group":"d0324dfd.0eb1f","order":0,"width":0,"height":0,"passthru":true,"decouple":"false","topic":"switch2","style":"","onvalue":"true","onvalueType":"bool","onicon":"","oncolor":"","offvalue":"false","offvalueType":"bool","officon":"","offcolor":"","x":260,"y":300,"wires":[["34085d23.5d8af2","6aee25e9.540e9c"]]},{"id":"6a025b56.0850b4","type":"ui_toast","z":"1e3af94f.280757","position":"top right","displayTime":"5","highlight":"","sendall":false,"outputs":0,"ok":"AAN","cancel":"UIT","raw":false,"topic":"Control Board 1","name":"Control Board 1","x":460,"y":100,"wires":[]},{"id":"6aee25e9.540e9c","type":"ui_toast","z":"1e3af94f.280757","position":"top right","displayTime":"5","highlight":"","sendall":false,"outputs":0,"ok":"AAN","cancel":"UIT","raw":false,"topic":"Control Board 2","name":"Control Board 2","x":460,"y":300,"wires":[]},{"id":"6167a5ee.11818c","type":"mqtt in","z":"1e3af94f.280757","name":"","topic":"robot/state","qos":"2","datatype":"auto","broker":"8db3fac0.99dd48","x":860,"y":40,"wires":[["a238741f.625fa8"]]},{"id":"a238741f.625fa8","type":"ui_text","z":"1e3af94f.280757","group":"c694ae2a.495e1","order":0,"width":0,"height":0,"name":"","label":"Last action: ","format":"{{msg.payload}}","layout":"row-center","x":1050,"y":40,"wires":[]},{"id":"58721b37.02e464","type":"comment","z":"1e3af94f.280757","name":"Basisstation 3","info":"","x":250,"y":440,"wires":[]},{"id":"a786f0bb.f23e5","type":"mqtt in","z":"1e3af94f.280757","name":"","topic":"controlBoard3","qos":"1","datatype":"auto","broker":"d2b469fd.d3a428","x":250,"y":560,"wires":[["e70dd432.0b72f8"]]},{"id":"e70dd432.0b72f8","type":"gate","z":"1e3af94f.280757","name":"control board 3","controlTopic":"switch3","defaultState":"closed","openCmd":"true","closeCmd":"false","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":460,"y":540,"wires":[["279470c9.fd62e"]]},{"id":"daec6134.f3df2","type":"ui_switch","z":"1e3af94f.280757","name":"","label":"control board 3","tooltip":"","group":"d0324dfd.0eb1f","order":0,"width":0,"height":0,"passthru":true,"decouple":"false","topic":"switch3","style":"","onvalue":"true","onvalueType":"bool","onicon":"","oncolor":"","offvalue":"false","offvalueType":"bool","officon":"","offcolor":"","x":260,"y":500,"wires":[["e70dd432.0b72f8","73edf29c.a4c4bc"]]},{"id":"73edf29c.a4c4bc","type":"ui_toast","z":"1e3af94f.280757","position":"top right","displayTime":"5","highlight":"","sendall":false,"outputs":0,"ok":"AAN","cancel":"UIT","raw":false,"topic":"Control Board 3","name":"Control Board 3","x":460,"y":500,"wires":[]},{"id":"cda388c9.76fc68","type":"comment","z":"1e3af94f.280757","name":"Basisstation 4","info":"","x":250,"y":620,"wires":[]},{"id":"e7e492b3.6d8b5","type":"mqtt in","z":"1e3af94f.280757","name":"","topic":"controlBoard4","qos":"1","datatype":"auto","broker":"d2b469fd.d3a428","x":250,"y":740,"wires":[["bb55fd22.6a8e8"]]},{"id":"bb55fd22.6a8e8","type":"gate","z":"1e3af94f.280757","name":"control board 4","controlTopic":"switch4","defaultState":"closed","openCmd":"true","closeCmd":"false","toggleCmd":"toggle","defaultCmd":"default","statusCmd":"status","persist":false,"x":460,"y":720,"wires":[["279470c9.fd62e"]]},{"id":"45ad8232.f3da1c","type":"ui_switch","z":"1e3af94f.280757","name":"","label":"control board 4","tooltip":"","group":"d0324dfd.0eb1f","order":0,"width":0,"height":0,"passthru":true,"decouple":"false","topic":"switch4","style":"","onvalue":"true","onvalueType":"bool","onicon":"","oncolor":"","offvalue":"false","offvalueType":"bool","officon":"","offcolor":"","x":260,"y":680,"wires":[["bb55fd22.6a8e8","863c9ef2.03007"]]},{"id":"863c9ef2.03007","type":"ui_toast","z":"1e3af94f.280757","position":"top right","displayTime":"5","highlight":"","sendall":false,"outputs":0,"ok":"AAN","cancel":"UIT","raw":false,"topic":"Control Board 4","name":"Control Board 4","x":460,"y":680,"wires":[]},{"id":"d2b469fd.d3a428","type":"mqtt-broker","name":"raspberry","broker":"localhost","port":"1883","clientid":"","usetls":false,"compatmode":false,"keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthPayload":"","closeTopic":"","closeQos":"0","closePayload":"","willTopic":"","willQos":"0","willPayload":""},{"id":"d0324dfd.0eb1f","type":"ui_group","name":"board selection","tab":"95f46fbc.80e64","order":2,"disp":true,"width":"6","collapse":false},{"id":"8db3fac0.99dd48","type":"mqtt-broker","name":"","broker":"localhost","port":"1883","clientid":"","usetls":false,"compatmode":false,"keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthPayload":"","closeTopic":"","closeQos":"0","closePayload":"","willTopic":"","willQos":"0","willPayload":""},{"id":"c694ae2a.495e1","type":"ui_group","name":"State","tab":"95f46fbc.80e64","order":3,"disp":true,"width":"6","collapse":false},{"id":"95f46fbc.80e64","type":"ui_tab","name":"physical programming","icon":"dashboard","disabled":false,"hidden":false}]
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


