# How to turn Ridgeback ON/OFF

Press the power button on the back of Ridgeback. Once the body lights are flashing red, clear the two stop
buttons (if necessary), and press the blinking red stop reset button. In a moment, the platform should go to
solid red lights in back, and solid white in front.

# How to drive Ridgeback with the PS4 Controller

Press the PS button on the Sony Bluetooth controller to sync the controller to Ridgeback. Once the #1 LED
on the top of the controller goes solid, you’re paired and ready to drive. 

Hold the L1 trigger button. Once there, you can experiment with the teleop controls: 
* Left thumbstick to translate in X and Y.
* Right thumbstick to rotate on the spot.


# How to connect Ridgeback to a WiFi network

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
connmanctl> connect wifi_123456_123456789123456789_managed_psk
```

After the connect line, connman will prompt you for your network’s ```passphrase```. Once connected, connman
will remember and attempt to reconnect on successive power-ons.


# Remote ROS Connectivity

Now that Ridgeback is on the wireless network, you can access it via SSH or as a remote ROS master.
Note that in the default configuration, the background ROS process running on Ridgeback launches with the
robot_upstart package, which is configured to set the ```ROS_HOSTNAME``` environment variable to the Ridgeback
PC’s hostname.

If your network resolves hostnames properly, connecting should be a matter of executing the following two
lines in your desktop (or sourcing a script containing these lines):

```
export ROS_MASTER_URI=http://cpr-ridgeback:11311           # Your robot’s hostname
export ROS_IP=__.__.__.__           # Your computer’s wireless IP address
```

If your network doesn’t resolve hostnames, you may need to add the following line to your /etc/hosts file:

```
__.__.__.__           cpr-ridgeback # The robot’s wireless IP address.
```

Once you believe everything is set up correctly, try running ```rostopic list```, which will verify that your machine can see the robot’s ROS master, and ```rostopic echo /mcu/status```, which will verify that the robot PC can see your machine in order to stream topics to it.

# Credits
This guide is inspired on the Clearpath Ridgeback user manual.