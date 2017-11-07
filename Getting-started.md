# Index

* [Physical Buttons](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#physical-buttons)
* [How to turn Ridgeback ON/OFF](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#how-to-turn-ridgeback-onoff)
* [Body Lights](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#body-lights)
* [How to drive Ridgeback with the provided PS4 Controller](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#how-to-drive-ridgeback-with-the-provided-ps4-controller)
* [How to connect Ridgeback to a WiFi network](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#how-to-connect-ridgeback-to-a-wifi-network)
* [Remote ROS Connectivity](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#remote-ros-connectivity)
* [Credits](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#credits)

## Physical Buttons
There are four push buttons located on the back of the Ridgeback: The two red mushroom stop buttons, the
stop reset button below the port side stop button, and the power ON/OFF button below the starboard side
stop. These are described further below:
* **Power ON/OFF**: Turns Ridgeback on or off. Note that the power button is a soft, momentary switch: to shut Ridgeback down, press and release it, and when the onboard PC has completed a safe power-down, the robot itself will de-power.

* **Stop (x2)**: Stops Ridgeback by placing the four integrated motor drivers into an electrical reset condition. This is intended as a backup option for immobilizing Ridgeback when autonomy software malfunctions or commands unintended motion. The stop buttons have a mechanical latch, which can be released by twisting the latched button.

* **Stop Reset**: Clears the electrically-enforced stop latch, allowing Ridgeback to run again after it has been stopped via one of the stop buttons. Note that the mushroom button’s mechanical latch must be cleared before the electrical reset can have any effect. 


## How to turn Ridgeback ON/OFF

1. Press the power button on the back of Ridgeback.
2. Once the body lights are flashing red, clear the four stop buttons (if necessary).
3. Press the blinking red stop reset button. 

In a moment, the platform should go to solid red lights in back, and solid white in front.

## Body Lights
Ridgeback includes eight RGB body lights, stacked in a pair on each corner of the chassis. These lights express system status according to Table 2, but in the absence of one of the low-level conditions, they can be commanded from ROS to display indications from autonomy or other higher-level software. See [http://wiki.ros.org/ridgeback_base](http://wiki.ros.org/ridgeback_base) for information on commanding the body lights.
* **Solid red**: The MCU is not in contact with the computer. That is, the rosserial connection is not active. This condition will be seen briefly on startup while Ridgeback’s computer is booting up. If it persists, or is seen after initialization, either the base node on the PC has crashed, the network switch has failed, or a
serious MCU error has occurred.

* **Red flashing**: Stop circuit is broken. Twist the mushroom buttons to ensure that they are unlatched, and check any external stop hardware, if present.

* **Yellow corner flashing**: All stops are closed but not reset, the stop loop is now only electrically latched. Press the stop reset button to enable full operation.

* **Flashing yellow**: Motor drivers not yet ready to drive. The motors have a brief initialization
sequence which must complete after a stop condition clears before they are ready to drive. If this condition persists, please contact support. 

* **Fading green**: Charger is connected, Ridgeback’s battery is charging. Note that the battery can also be charged with the platform off. This indication will only be seen if the charger is connected while Ridgeback is powered up.
* **Headlights/taillights**: When Ridgeback is ready to drive, the front will change from red to white. The intensity of the head and tail lights will increase slightly when actually in motion. This is the status which may be overridden by publishing your own light patterns to the cmd_lights ROS topic.


## How to drive Ridgeback with the provided PS4 Controller

Press the PS button on the Sony Bluetooth controller to sync the controller to Ridgeback. Once the #1 LED
on the top of the controller goes solid, you’re paired and ready to drive. 

Hold the L1 trigger button. Once there, you can experiment with the teleop controls: 
* Left thumbstick to translate in X and Y.
* Right thumbstick to rotate on the spot.


## How to connect Ridgeback to a WiFi network

To get Ridgeback connected to your local wifi, you must first access the internal computer using a wired
connection. Open the User Bay, and connect to one of the the network ports with a standard ethernet cable. Now, set your laptop’s ethernet port to a static IP such as 192.168.131.51, and connect via SSH to
```administrator@192.168.131.1```. The default password is ```clearpath```.

Once connected via wire, execute ```connmanctl``` to enter the command line interface for Connman, from which
you can configure Ridgeback to either join an existing network, or supply its own standalone access point. An
example session to connect to an existing network:

```
connmanctl> enable wifi
connmanctl> scan wifi
connmanctl> services
connmanctl> agent on
connmanctl> connect <WIFI_CONN_ID>
connmanctl> config <WIFI_CONN_ID> --ipv4 manual 192.168.125.2 255.255.255.0 192.168.125.5
connmanctl> config <WIFI_CONN_ID> --nameservers 8.8.8.8 8.8.4.4
```

After the connect line, connman will prompt you for your network’s ```passphrase```. Once connected, connman
will remember and attempt to reconnect on successive power-ons.


## Remote ROS Connectivity

Now that Ridgeback is on the wireless network, you can access it via SSH or as a remote ROS master.
Note that in the default configuration, the background ROS process running on Ridgeback launches with the
robot_upstart package, which is configured to set the ```ROS_HOSTNAME``` environment variable to the Ridgeback
PC’s hostname.

If your network resolves hostnames properly, connecting should be a matter of executing the following two
lines in your desktop, or pasting them in the ```~/.bashrc``` file of your PC and of Ridgeback:

```
export ROS_MASTER_URI=http://cpr-ridgeback:11311           # Your robot’s hostname
export ROS_IP=__.__.__.__           # Your computer’s wireless IP address
```

If your network doesn’t resolve hostnames, you may need to add the following line to your /etc/hosts file:

```
__.__.__.__           cpr-ridgeback # The robot’s wireless IP address.
```

Once you believe everything is set up correctly, try running ```rostopic list```, which will verify that your machine can see the robot’s ROS master, and ```rostopic echo /mcu/status```, which will verify that the robot PC can see your machine in order to stream topics to it.

## Credits
This guide is based on the instructions present in the [Clearpath Ridgeback user manual](https://github.com/YoshuaNava/rplfloor7_manuals.git).