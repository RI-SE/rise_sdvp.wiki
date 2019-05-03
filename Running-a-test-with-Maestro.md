Running a test with the Maestro server is as easy as pie. Just follow the steps below and you'll be on your way.

# Following a Trajectory file
To get your object to follow a trajectory, you will need to complete following steps:
**Note:** You will need a running Maestro server to get this to work. Use [this](#) guide if you don't already have one.

## 1. Start the GUC
You can follow [this](https://github.com/RI-SE/Maestro-Tools/wiki/User-Guide:-GUC) guide to get started with the GUC. Once you have connected, you may proceed to the next step.

## 2. Setup the RC-Car

### Power on

The RC-car has a main switch for powering up the device. This switch is shown in red below.

<Image>

* To turn the power on, you move the flip-switch marked in green to a horizontal position. 
* To turn the power off, you press the button marked in red so that the flip-switch mentioned above returns to its diagonal position.

Once the the raspberry on the car has booted, you should see the Ubuntu-Mate Desktop.

### (Optional) Connect the Modem 
The RC-Car is able to use the onboard 4G-modem while on the Astazero-testtrack to connect to the network. The car will attempt to do so automatically but in the case this fails, you may want to try and start it manually.

The can be done by executing the StartModem.sh script on the desktop.

To verify that it works, open a terminal and run Ifconfig, the modem should appear as a pppoe-device and you should see and IP address. 

You may still use the Wifi to connect to a network if you do not require the modem for your purposes.

### Starting the Car Client
The Car Client is a program on the RC-Car which communicates with the server so that you will be able to tell it what to do. 

To start the Car Client, execute the MaestroStart.sh script on the desktop. You should see a new window appear. In the top left corner of this window you should see one or more IP-Addresses. Only the addresses visible here are usable when connecting to the server.


To exit the Car client, simply swipe left on the touchscreen and press the close button as shown below.

<GIF>

## 3. Start testing!

Everything should be working at this point and you can follow [this](https://github.com/RI-SE/Maestro-Tools/wiki/User-Guide:-GUC) guide to start testing.

