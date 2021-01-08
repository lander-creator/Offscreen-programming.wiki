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
Open the Raspberry Pi Terminal or use Putty. SSH using Windows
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

Edit default values in "variables.sh" file. Although pi-ap will probably "just-work" without changing anything (assuming you're not using same subnet as the Pi's 192.168.0.0/28 used to assign AP clients IPs). I really suggest you change at least the SSID & APWPASSWD variables:
```console
sudo nano variables.sh
```
<img src="https://github.com/lander-creator/Offscreen-programming/blob/main/Pictures/SSID%26PASS.png">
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


